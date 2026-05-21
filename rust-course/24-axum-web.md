# Module 24 — Web Services with Axum

> Goal: build a production HTTP server. Axum is the dominant Rust web framework — built on Tokio, Hyper, and Tower. After this module you can build, test, and deploy a Spring-Boot-equivalent Rust service.

---

## 1. The stack

A typical Rust web service uses:
- **Axum** — the web framework. Routes, handlers, extractors, response types.
- **Tokio** — the async runtime (Module 19).
- **Hyper** — the HTTP/1 + HTTP/2 implementation, beneath Axum.
- **Tower** — middleware abstractions (timeouts, retries, logging, auth).
- **Serde** — JSON / form / query serialization (Module 26).
- **Tracing** — structured logging (Module 26).
- **SQLx / SeaORM / Diesel** — database (Module 25).

Axum doesn't reinvent — it composes these well-established crates.

---

## 2. The minimal Axum app

`Cargo.toml`:
```toml
[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

`src/main.rs`:
```rust
use axum::{Router, routing::get};

#[tokio::main]
async fn main() {
    let app = Router::new().route("/", get(|| async { "Hello, world!" }));
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```
$ cargo run
$ curl localhost:3000
Hello, world!
```

That's a working HTTP server.

---

## 3. Handlers — async functions

```rust
async fn hello() -> &'static str { "hi" }

async fn greet(Path(name): Path<String>) -> String {
    format!("Hello, {name}!")
}

async fn health() -> impl IntoResponse {
    (StatusCode::OK, "OK")
}
```

A handler is an `async fn` that:
- Takes any number of **extractors** as parameters.
- Returns a type that implements **`IntoResponse`**.

The framework introspects the handler's signature; extractors pull data from the request, the response type writes the response. No reflection — pure types.

### 3.1 Extractors — pulling data from the request

```rust
use axum::{
    extract::{Path, Query, Json, State},
    http::{HeaderMap, StatusCode},
};

#[derive(Deserialize)]
struct Pagination { page: u32, per_page: u32 }

async fn endpoint(
    Path(id): Path<u64>,                          // /users/:id
    Query(pagination): Query<Pagination>,         // ?page=1&per_page=20
    headers: HeaderMap,                            // request headers
    Json(body): Json<CreateRequest>,              // JSON body, deserialized
) -> impl IntoResponse {
    // ...
}
```

Extractors implement `FromRequest` / `FromRequestParts`. Common ones:
- `Path<T>` — typed URL path parameters.
- `Query<T>` — typed query string.
- `Json<T>` — JSON body, deserialized via serde.
- `Form<T>` — form-encoded body.
- `State<T>` — shared application state (DB pools, config).
- `Extension<T>` — request-scoped extensions inserted by middleware.
- `HeaderMap` — raw headers.
- `String`, `Vec<u8>` — raw body.

### 3.2 Response types

Anything implementing `IntoResponse`:
- `&'static str`, `String` — text/plain.
- `Json<T>` — application/json.
- `(StatusCode, body)` — explicit status code + body.
- `impl IntoResponse` — type-erased; compose as needed.
- `Result<T, E>` where both implement `IntoResponse` — handle errors.

Common patterns:
```rust
async fn ok() -> Json<User> {
    Json(User { id: 1, name: "Alice".into() })
}

async fn created() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(User { id: 1, name: "Alice".into() }))
}

async fn maybe() -> Result<Json<User>, StatusCode> {
    Err(StatusCode::NOT_FOUND)
}
```

---

## 4. Routing

```rust
use axum::{Router, routing::{get, post, delete}};

let app = Router::new()
    .route("/users", get(list_users).post(create_user))
    .route("/users/:id", get(get_user).delete(delete_user))
    .route("/health", get(health));
```

Method shortcuts (`get`, `post`, `put`, `delete`, `patch`, `head`, `options`, `trace`) take handlers. `.route(path, ...)` registers; chained `.method(handler)` adds verbs to the same path.

### 4.1 Nested routers

```rust
let api = Router::new()
    .route("/users", get(list_users))
    .route("/orders", get(list_orders));

let app = Router::new()
    .nest("/api/v1", api)
    .route("/health", get(health));
```

Module your service with nested routers. Each can have its own state, middleware, etc.

### 4.2 Path parameters

```rust
.route("/users/:id", get(get_user))
.route("/users/:id/orders/:order_id", get(get_order))
```

Wildcards: `*rest` for "everything after this":
```rust
.route("/files/*path", get(serve_file))
```

---

## 5. Shared state

Axum passes shared state via the `State<T>` extractor. Common pattern: a struct holding the database pool, config, etc.

```rust
use axum::{Router, extract::State, routing::get};
use std::sync::Arc;

#[derive(Clone)]
struct AppState {
    db: sqlx::PgPool,
    config: Config,
}

async fn list_users(State(state): State<AppState>) -> Json<Vec<User>> {
    let users = sqlx::query_as::<_, User>("SELECT * FROM users")
        .fetch_all(&state.db).await.unwrap();
    Json(users)
}

#[tokio::main]
async fn main() {
    let state = AppState { db: connect_db().await, config: Config::load() };

    let app = Router::new()
        .route("/users", get(list_users))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

`AppState` must be `Clone`. Cheap clones for the inner types matter — `sqlx::PgPool` and `Arc<T>` are cheap. Wrap large or non-cloneable state in `Arc<T>`.

You can also use `Extension<T>` for state attached to a request via middleware (less common now that `State` is the idiomatic mechanism).

---

## 6. JSON request and response

The serde integration is seamless:

```rust
use axum::{Json, extract::State};
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
struct CreateUserRequest { name: String, email: String }

#[derive(Serialize)]
struct UserView { id: u64, name: String, email: String }

async fn create_user(
    State(state): State<AppState>,
    Json(req): Json<CreateUserRequest>,
) -> Result<(StatusCode, Json<UserView>), AppError> {
    let user = state.repo.create(&req.name, &req.email).await?;
    Ok((StatusCode::CREATED, Json(UserView { id: user.id, name: user.name, email: user.email })))
}
```

Returning `Json<T>` writes JSON with `Content-Type: application/json`. The `Json` extractor parses incoming JSON.

If parsing fails, Axum returns 400 with an error body. You can override via custom error types (next).

---

## 7. Errors as HTTP responses

Define an app-wide error type implementing `IntoResponse`:

```rust
use axum::{http::StatusCode, response::{IntoResponse, Response}, Json};
use thiserror::Error;
use serde_json::json;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("not found: {0}")]
    NotFound(String),

    #[error("bad request: {0}")]
    BadRequest(String),

    #[error("database error")]
    Database(#[from] sqlx::Error),

    #[error("internal error")]
    Internal(#[from] anyhow::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, msg) = match &self {
            AppError::NotFound(_)   => (StatusCode::NOT_FOUND, self.to_string()),
            AppError::BadRequest(_) => (StatusCode::BAD_REQUEST, self.to_string()),
            AppError::Database(_) | AppError::Internal(_) => {
                tracing::error!(?self, "internal error");
                (StatusCode::INTERNAL_SERVER_ERROR, "internal error".to_string())
            }
        };
        (status, Json(json!({ "error": msg }))).into_response()
    }
}
```

Now handlers can `?` any error that converts via `From` into `AppError`. The framework catches the `Err` and emits a JSON response with the right status. This is Spring's `@ControllerAdvice` pattern, statically typed.

---

## 8. Middleware via Tower

Tower is the middleware abstraction. Axum middleware is Tower middleware.

```rust
use tower_http::{trace::TraceLayer, cors::CorsLayer, timeout::TimeoutLayer};
use std::time::Duration;

let app = Router::new()
    .route("/users", get(list_users))
    .layer(TraceLayer::new_for_http())                         // request/response logging
    .layer(TimeoutLayer::new(Duration::from_secs(10)))         // request timeout
    .layer(CorsLayer::permissive())                            // CORS for browsers
    .with_state(state);
```

`tower-http` ships standard middleware: tracing, timeout, CORS, compression, body limits, auth helpers, request IDs.

For custom middleware, Axum provides `axum::middleware::from_fn`:

```rust
use axum::{middleware, response::Response, http::Request};

async fn auth_middleware(
    req: Request<axum::body::Body>,
    next: middleware::Next,
) -> Response {
    // inspect req, possibly short-circuit
    let response = next.run(req).await;
    // post-process response
    response
}

let app = Router::new()
    .route("/users", get(list_users))
    .layer(middleware::from_fn(auth_middleware));
```

Layers compose: outer-most layer wraps inner ones. Order of `.layer(...)` calls reads from inner-most to outer-most — read bottom-to-top.

---

## 9. Validation

For input validation, the `validator` crate works well with serde:

```rust
use serde::Deserialize;
use validator::Validate;

#[derive(Deserialize, Validate)]
struct CreateUserRequest {
    #[validate(length(min = 1, max = 100))]
    name: String,
    #[validate(email)]
    email: String,
}
```

In your handler, call `req.validate()?` after extraction (or wrap with a custom extractor).

---

## 10. Testing handlers

You can test handlers as plain async functions:

```rust
#[tokio::test]
async fn list_users_returns_users() {
    let state = AppState::test();
    let response = list_users(State(state)).await;
    // assert on the response
}
```

For full HTTP testing, `axum::Router` can be used with `tower::ServiceExt::oneshot`:

```rust
use axum::{body::Body, http::Request};
use tower::ServiceExt;

#[tokio::test]
async fn health_endpoint() {
    let app = Router::new().route("/health", get(|| async { "OK" }));
    let response = app
        .oneshot(Request::builder().uri("/health").body(Body::empty()).unwrap())
        .await
        .unwrap();
    assert_eq!(response.status(), StatusCode::OK);
}
```

`oneshot` invokes the router with a `Request`, returns a `Response`. No real network needed.

For end-to-end tests with a real server, use `axum-test` or spawn the app on a random port.

---

## 11. Configuration

The `figment` or `config` crate handles layered config (file + env vars + defaults). Or roll your own with `serde`:

```rust
#[derive(Debug, Deserialize)]
struct Config {
    pub db_url: String,
    pub port: u16,
    pub log_level: String,
}

impl Config {
    fn from_env() -> anyhow::Result<Self> {
        Ok(Config {
            db_url: std::env::var("DB_URL")?,
            port: std::env::var("PORT").unwrap_or_else(|_| "3000".into()).parse()?,
            log_level: std::env::var("LOG_LEVEL").unwrap_or_else(|_| "info".into()),
        })
    }
}
```

Initialize once at startup; pass into `AppState`.

---

## 12. Layered architecture in an Axum app

The Spring-style layering carries over:

```
HTTP   (controllers — handlers + extractors)
  ↓
Service (business logic)
  ↓
Repository (database / external API access)
  ↓
Database / external services
```

Each layer is its own module:
```
src/
├── main.rs           ← server setup, router, state
├── config.rs
├── error.rs           ← AppError
├── handlers/          ← thin Axum handlers
│   ├── mod.rs
│   ├── users.rs
│   └── orders.rs
├── service/           ← business logic
│   ├── mod.rs
│   └── user_service.rs
└── repo/              ← persistence
    ├── mod.rs
    └── user_repo.rs
```

Each module has narrow responsibility — same as Module 27 of the Java course.

---

## 13. A complete worked example

```rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    response::{IntoResponse, Response},
    routing::get, Json, Router,
};
use serde::{Deserialize, Serialize};
use std::sync::{Arc, RwLock};
use std::collections::HashMap;
use thiserror::Error;

#[derive(Clone)]
struct AppState {
    users: Arc<RwLock<HashMap<u64, User>>>,
    next_id: Arc<RwLock<u64>>,
}

#[derive(Clone, Serialize, Deserialize, Debug)]
struct User { id: u64, name: String }

#[derive(Deserialize)]
struct CreateUserRequest { name: String }

#[derive(Debug, Error)]
enum AppError {
    #[error("not found: user {0}")]
    NotFound(u64),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        match self {
            AppError::NotFound(id) =>
                (StatusCode::NOT_FOUND, Json(serde_json::json!({"error": format!("user {} not found", id)}))).into_response(),
        }
    }
}

async fn list_users(State(s): State<AppState>) -> Json<Vec<User>> {
    let users = s.users.read().unwrap();
    Json(users.values().cloned().collect())
}

async fn get_user(State(s): State<AppState>, Path(id): Path<u64>) -> Result<Json<User>, AppError> {
    s.users.read().unwrap().get(&id).cloned().map(Json).ok_or(AppError::NotFound(id))
}

async fn create_user(
    State(s): State<AppState>,
    Json(req): Json<CreateUserRequest>,
) -> (StatusCode, Json<User>) {
    let mut next_id = s.next_id.write().unwrap();
    *next_id += 1;
    let user = User { id: *next_id, name: req.name };
    s.users.write().unwrap().insert(user.id, user.clone());
    (StatusCode::CREATED, Json(user))
}

#[tokio::main]
async fn main() {
    let state = AppState {
        users: Arc::new(RwLock::new(HashMap::new())),
        next_id: Arc::new(RwLock::new(0)),
    };

    let app = Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    println!("listening on 3000");
    axum::serve(listener, app).await.unwrap();
}
```

A full CRUD-ish service in ~70 lines. Replace the `Arc<RwLock<HashMap>>` with `sqlx::PgPool` for real persistence (Module 25).

```
$ curl localhost:3000/users
[]
$ curl -X POST localhost:3000/users -H 'Content-Type: application/json' -d '{"name":"Alice"}'
{"id":1,"name":"Alice"}
$ curl localhost:3000/users/1
{"id":1,"name":"Alice"}
$ curl localhost:3000/users/99
{"error":"user 99 not found"}
```

---

## 14. Practical advice

- **Keep handlers thin.** Extract data, call a service, return a response.
- **Define one app-wide error type** with `IntoResponse`. Use `?` everywhere.
- **Centralize state in one struct.** Pass via `State`.
- **Add tracing early.** `TraceLayer` + `tracing` (Module 26) gives you structured request logs free.
- **Use Tower middleware** for cross-cutting (timeout, auth, rate limiting).
- **Test handlers as plain async fns** for unit tests; use `oneshot` for HTTP-level tests.

---

## 15. Try this

1. Build the example above. Add `PUT /users/:id` (update) and `DELETE /users/:id`.
2. Add a `TraceLayer` and `TimeoutLayer`. Verify timeouts and request logs.
3. Add a custom error variant `AppError::DuplicateEmail`. Map it to 409 Conflict in `IntoResponse`.
4. Write an integration test with `oneshot` that posts a user and then GETs it.

---

**Next:** [Module 25 — Persistence: SQLx and Diesel](./25-persistence.md)
