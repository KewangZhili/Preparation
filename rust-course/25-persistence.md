# Module 25 — Persistence: SQLx and Diesel

> Goal: connect to a database, run queries, manage transactions and migrations. Choose between SQLx (async, query-string-based, compile-time-checked) and Diesel (sync, type-safe DSL). After this module you can build the data layer of any Rust service.

---

## 1. The two leading crates

**SQLx** — async, raw SQL strings, *compile-time* query verification against a live database. Most Tokio-based services use SQLx.

**Diesel** — sync (with `diesel-async` for async), Rust DSL for queries. Stronger type safety but more learning curve. Heavy in larger codebases that prefer DSL over SQL.

A third common one is **SeaORM** — async, ActiveRecord-style. Won't cover here; recognize when you see it.

---

## 2. SQLx — the workhorse

`Cargo.toml`:
```toml
[dependencies]
sqlx = { version = "0.7", features = ["runtime-tokio", "postgres", "macros", "chrono", "uuid"] }
tokio = { version = "1", features = ["full"] }
```

Pick your DB feature: `postgres`, `mysql`, `sqlite`, `mssql`. Pick your runtime: `runtime-tokio` or `runtime-async-std`.

### 2.1 Connecting

```rust
use sqlx::postgres::PgPoolOptions;

#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {
    let pool = PgPoolOptions::new()
        .max_connections(10)
        .connect("postgres://user:pass@localhost/dbname").await?;

    // ...
    Ok(())
}
```

`PgPool` is a connection pool — clone it cheaply (it's an `Arc` internally). Pass it around in your `AppState`.

### 2.2 Query macros — compile-time verification

The flagship feature: `query!` and `query_as!` macros that **verify your SQL against a live database at compile time**.

```rust
let row = sqlx::query!("SELECT id, name FROM users WHERE id = $1", user_id)
    .fetch_one(&pool)
    .await?;

println!("{} {}", row.id, row.name);
```

At compile time, `cargo build` connects to the database (URL from `DATABASE_URL` env var) and verifies:
- The SQL parses.
- Tables and columns exist.
- The number and type of `$N` parameters matches.
- The result columns match what you expect.

`row.id` is typed `i32` (or whatever the column is). No string parsing, no runtime reflection.

For offline builds (CI, no DB available), `cargo sqlx prepare` generates a `sqlx-data.json` cache that the macro uses instead.

### 2.3 `query_as!` for typed rows

```rust
#[derive(Debug, sqlx::FromRow)]
struct User { id: i64, name: String, email: String }

let users = sqlx::query_as!(User, "SELECT id, name, email FROM users WHERE active = true")
    .fetch_all(&pool)
    .await?;
```

Maps each row into a `User`. The struct field names match column names; types must match.

### 2.4 Non-macro queries

When the macro isn't enough (dynamic SQL, complex types), use the `query` and `query_as` builder functions:

```rust
let users: Vec<User> = sqlx::query_as::<_, User>("SELECT * FROM users WHERE city = $1")
    .bind(city)
    .fetch_all(&pool)
    .await?;
```

No compile-time SQL check; runtime errors if the SQL is bad.

### 2.5 The four fetch methods

```rust
.fetch_one(&pool).await?            // exactly one row; error otherwise
.fetch_optional(&pool).await?       // zero or one row → Option<T>
.fetch_all(&pool).await?            // all rows → Vec<T>
.fetch(&pool)                       // streaming: returns a Stream<Item=T>
```

Streaming for huge result sets: process row-by-row without loading all into memory.

### 2.6 Insert / update / delete

```rust
let id: i64 = sqlx::query!(
    "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
    name, email
)
.fetch_one(&pool)
.await?
.id;

let rows_affected = sqlx::query!("UPDATE users SET name = $1 WHERE id = $2", new_name, id)
    .execute(&pool)
    .await?
    .rows_affected();

sqlx::query!("DELETE FROM users WHERE id = $1", id)
    .execute(&pool)
    .await?;
```

`.execute()` returns a query result with `rows_affected()`. `.fetch_one()` for `RETURNING`.

### 2.7 Transactions

```rust
let mut tx = pool.begin().await?;

sqlx::query!("INSERT INTO accounts (user_id, balance) VALUES ($1, $2)", user_id, 0)
    .execute(&mut *tx)               // note: &mut *tx — deref pattern
    .await?;

sqlx::query!("INSERT INTO logs (event) VALUES ($1)", "account_created")
    .execute(&mut *tx)
    .await?;

tx.commit().await?;                  // or tx.rollback()
```

`tx` is a `Transaction<'_, Postgres>`. If you drop it without committing, it rolls back. The `&mut *tx` is the way to pass the transaction as the executor.

### 2.8 Migrations

`sqlx-cli` provides migrations:
```
$ cargo install sqlx-cli
$ sqlx migrate add create_users
```

Creates `migrations/<timestamp>_create_users.sql`. Edit it:
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE
);
```

Apply:
```
$ sqlx migrate run
```

Or in code:
```rust
sqlx::migrate!("./migrations").run(&pool).await?;
```

Migrations are tracked in a `_sqlx_migrations` table; only unapplied ones run.

---

## 3. Patterns — the repository layer

A clean architecture wraps SQLx in a repository so the rest of the code uses domain types:

```rust
pub struct UserRepo {
    pool: sqlx::PgPool,
}

impl UserRepo {
    pub fn new(pool: sqlx::PgPool) -> Self { Self { pool } }

    pub async fn find_by_id(&self, id: i64) -> Result<Option<User>, sqlx::Error> {
        sqlx::query_as!(User, "SELECT id, name, email FROM users WHERE id = $1", id)
            .fetch_optional(&self.pool)
            .await
    }

    pub async fn create(&self, name: &str, email: &str) -> Result<User, sqlx::Error> {
        sqlx::query_as!(User,
            "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id, name, email",
            name, email
        ).fetch_one(&self.pool).await
    }

    pub async fn list(&self) -> Result<Vec<User>, sqlx::Error> {
        sqlx::query_as!(User, "SELECT id, name, email FROM users ORDER BY id")
            .fetch_all(&self.pool)
            .await
    }
}
```

The service layer talks to `UserRepo`, not SQLx directly. Easy to mock at the repository boundary for unit tests; SQLx only appears in the repo crate.

---

## 4. Connection pooling

`PgPool` is a connection pool. `pool.acquire()` gets a connection; the connection returns to the pool on drop.

Tuning:
```rust
PgPoolOptions::new()
    .max_connections(50)                // upper bound
    .min_connections(5)                  // keep some warm
    .acquire_timeout(Duration::from_secs(3))
    .idle_timeout(Some(Duration::from_secs(600)))
    .connect(&db_url).await?;
```

Set `max_connections` based on your DB's connection limits and the number of concurrent requests you expect. Per-pod values of 10–50 are typical for web services.

---

## 5. Diesel — type-safe DSL

`Cargo.toml`:
```toml
[dependencies]
diesel = { version = "2", features = ["postgres", "chrono", "uuid"] }
diesel-async = { version = "0.4", features = ["postgres", "deadpool"] }   # optional async
```

`diesel-cli`:
```
$ cargo install diesel_cli --no-default-features --features postgres
$ diesel setup
$ diesel migration generate create_users
```

### 5.1 Schema

After running migrations, Diesel generates `schema.rs`:
```rust
diesel::table! {
    users (id) {
        id -> Int8,
        name -> Text,
        email -> Text,
    }
}
```

This is the source of compile-time type safety.

### 5.2 Queries

```rust
use diesel::prelude::*;
use crate::schema::users;

#[derive(Queryable, Selectable)]
#[diesel(table_name = users)]
struct User { id: i64, name: String, email: String }

#[derive(Insertable)]
#[diesel(table_name = users)]
struct NewUser<'a> { name: &'a str, email: &'a str }

fn list_users(conn: &mut PgConnection) -> Vec<User> {
    users::table
        .order(users::id.asc())
        .select(User::as_select())
        .load(conn)
        .unwrap()
}

fn create_user(conn: &mut PgConnection, name: &str, email: &str) -> User {
    diesel::insert_into(users::table)
        .values(&NewUser { name, email })
        .returning(User::as_returning())
        .get_result(conn)
        .unwrap()
}
```

The query builder is strongly typed — `users::name.eq("alice")` is type-checked against the schema. SQL syntax errors become compile errors. Filtering, joining, ordering all have typed APIs.

### 5.3 SQLx vs Diesel — when to pick which

- **SQLx** — async, write SQL directly, lighter learning curve. Most modern services use it.
- **Diesel** — strong type safety, complex queries via DSL, more mature ecosystem for migrations. Older, larger codebases often use it.

If you're starting fresh and async is in the mix, SQLx is the pragmatic default. If you'd rather write SQL in a type-checked DSL than as strings, Diesel is excellent.

---

## 6. Connection pooling for Diesel

Use `r2d2` (sync) or `deadpool` (async). For async + Postgres:
```rust
use diesel_async::pooled_connection::deadpool::Pool;
use diesel_async::pooled_connection::AsyncDieselConnectionManager;
use diesel_async::AsyncPgConnection;

let manager = AsyncDieselConnectionManager::<AsyncPgConnection>::new(db_url);
let pool: Pool<AsyncPgConnection> = Pool::builder(manager).max_size(10).build()?;
```

---

## 7. Common patterns

### 7.1 Pagination

```rust
sqlx::query_as!(User,
    "SELECT id, name, email FROM users ORDER BY id LIMIT $1 OFFSET $2",
    per_page, page * per_page
).fetch_all(&pool).await?
```

### 7.2 Search

```rust
sqlx::query_as!(User,
    "SELECT id, name, email FROM users WHERE name ILIKE $1",
    format!("%{}%", search_term)
).fetch_all(&pool).await?
```

For free-text or relevance, use Postgres full-text search (`tsvector`/`tsquery`) or external (Elasticsearch, Meilisearch).

### 7.3 Optimistic locking

```sql
UPDATE users SET name = $1, version = version + 1
WHERE id = $2 AND version = $3
```

If `rows_affected` is 0, someone else updated; reload and retry.

### 7.4 Bulk insert

```rust
sqlx::query!(
    "INSERT INTO logs (event, ts) SELECT * FROM UNNEST($1::TEXT[], $2::TIMESTAMPTZ[])",
    events as &[&str], timestamps as &[chrono::DateTime<chrono::Utc>]
).execute(&pool).await?;
```

`UNNEST` of arrays is the Postgres idiom for one-shot bulk insert.

---

## 8. Testing

Two approaches:

### 8.1 Real DB in tests (preferred)

Use `testcontainers` to spin up a real Postgres in a Docker container per test:

```rust
use testcontainers::{clients, images::postgres};

#[tokio::test]
async fn user_crud() {
    let docker = clients::Cli::default();
    let pg = docker.run(postgres::Postgres::default());
    let port = pg.get_host_port_ipv4(5432);
    let url = format!("postgres://postgres:postgres@localhost:{}/postgres", port);

    let pool = sqlx::PgPool::connect(&url).await.unwrap();
    sqlx::migrate!().run(&pool).await.unwrap();

    let repo = UserRepo::new(pool);
    let user = repo.create("Alice", "alice@example.com").await.unwrap();
    let fetched = repo.find_by_id(user.id).await.unwrap().unwrap();
    assert_eq!(fetched.name, "Alice");
}
```

Slower than in-memory but realistic — catches SQL bugs.

### 8.2 Trait-based mocks

Define a `UserRepository` trait; have `PostgresUserRepo` and `InMemoryUserRepo` implementations. Test the service layer with the in-memory one. Same as Module 23.

```rust
trait UserRepository: Send + Sync {
    async fn find(&self, id: i64) -> Result<Option<User>, ...>;
    ...
}
```

(Use `#[async_trait]` for older Rust or for `dyn UserRepository` compatibility.)

---

## 9. A worked vertical slice

```rust
// repo.rs
use sqlx::PgPool;

#[derive(Debug, Clone)]
pub struct User { pub id: i64, pub name: String, pub email: String }

#[derive(Clone)]
pub struct UserRepo { pool: PgPool }

impl UserRepo {
    pub fn new(pool: PgPool) -> Self { Self { pool } }

    pub async fn find(&self, id: i64) -> Result<Option<User>, sqlx::Error> {
        sqlx::query_as!(User, "SELECT id, name, email FROM users WHERE id = $1", id)
            .fetch_optional(&self.pool).await
    }

    pub async fn create(&self, name: &str, email: &str) -> Result<User, sqlx::Error> {
        sqlx::query_as!(User,
            "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id, name, email",
            name, email
        ).fetch_one(&self.pool).await
    }
}

// service.rs
pub struct UserService { repo: UserRepo }

impl UserService {
    pub fn new(repo: UserRepo) -> Self { Self { repo } }

    pub async fn create_user(&self, name: &str, email: &str) -> Result<User, AppError> {
        if !email.contains('@') {
            return Err(AppError::BadRequest("invalid email".into()));
        }
        self.repo.create(name, email).await.map_err(Into::into)
    }
}

// main.rs
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let pool = sqlx::PgPool::connect(&std::env::var("DATABASE_URL")?).await?;
    sqlx::migrate!().run(&pool).await?;

    let repo = UserRepo::new(pool);
    let service = UserService::new(repo);

    // ... wire into Axum ...
    Ok(())
}
```

Repo + service + DB pool — the vertical slice you'll write and rewrite.

---

## 10. Practical advice

- **Start with SQLx** for new services. Pick Diesel if your team is already on it.
- **Use migrations** (`sqlx-cli` / `diesel-cli`). Never hand-edit production schema.
- **Wrap DB access in repositories.** Service layer doesn't see SQL.
- **Use a connection pool.** Tune `max_connections`.
- **Use `RETURNING`** to avoid follow-up SELECT after INSERT.
- **Use transactions for multi-step writes.** Drop without commit = rollback.
- **Test against a real DB** (Testcontainers) for integration tests. Mock the repo trait for service-level unit tests.

---

## 11. Try this

1. Set up a SQLx + Postgres project: install `sqlx-cli`, create a `users` migration, run it, query the table.
2. Implement a `UserRepo` with `create`, `find`, `list`, `delete`. Wire it into Axum from Module 24.
3. Add a transactional `transfer(from_id, to_id, amount)` that updates two account balances atomically.
4. (Optional) Try the same with Diesel. Compare ergonomics.

---

**Next:** [Module 26 — Enterprise patterns](./26-enterprise-patterns.md)
