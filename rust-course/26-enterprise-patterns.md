# Module 26 — Enterprise Patterns: Tracing, Serde, Layering

> Goal: structure a production Rust service. Layered architecture (controller / service / repo). Serde for JSON. Tracing for structured, async-aware logging. Configuration. Graceful shutdown. After this module you can read and write any production-grade Rust service.

---

## 1. Layered architecture (recap, then concretized)

The same Spring-Boot-style layering applies in Rust. Module 24 sketched it; here it is in detail.

```
inbound (HTTP, gRPC, message broker)
              │
       ┌──────▼──────┐
       │  Handlers   │   Axum extractors → service calls
       └──────┬──────┘
              │ DTOs (often records / records-of-Serde structs)
       ┌──────▼──────┐
       │  Services   │   business logic; orchestration
       └──────┬──────┘
              │ domain types
       ┌──────▼──────┐
       │ Repositories│   persistence (SQLx, etc.)
       └──────┬──────┘
              │ SQL / external APIs
       ┌──────▼──────┐
       │  Database   │
       └─────────────┘
```

Responsibilities:
- **Handlers** — translate Axum request → service call. Thin: validate, deserialize, call, format response.
- **Services** — encode business rules. Take repository/clock/etc. as constructor params; trait-based for testability.
- **Repositories** — single-purpose persistence. Hide SQL from upstream layers.

Keep the layers **unidirectional**: handlers → services → repositories. Don't call services from repositories.

---

## 2. Serde — serialization and deserialization

The single most-used non-stdlib crate. Lets you (de)serialize Rust types to/from JSON, TOML, YAML, MessagePack, bincode, etc.

`Cargo.toml`:
```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

### 2.1 Basic usage

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Debug)]
struct User {
    id: u64,
    name: String,
    email: String,
}

let u = User { id: 1, name: "Alice".into(), email: "a@b.com".into() };
let json: String = serde_json::to_string(&u)?;
println!("{}", json);                   // {"id":1,"name":"Alice","email":"a@b.com"}

let parsed: User = serde_json::from_str(&json)?;
```

`#[derive(Serialize, Deserialize)]` generates the trait impls at compile time.

### 2.2 Customizing field names

```rust
#[derive(Serialize, Deserialize)]
struct User {
    #[serde(rename = "userId")]
    id: u64,

    name: String,

    #[serde(default)]                     // missing field → default
    nickname: Option<String>,

    #[serde(skip_serializing_if = "Option::is_none")]   // omit if None
    avatar: Option<String>,

    #[serde(skip)]                        // never (de)serialize this field
    cached: u64,
}
```

For *all* fields at once:
```rust
#[serde(rename_all = "camelCase")]      // userId, firstName, etc.
struct User { user_id: u64, first_name: String }
```

Common values: `camelCase`, `snake_case`, `kebab-case`, `SCREAMING_SNAKE_CASE`, `PascalCase`.

### 2.3 Enum serialization

Default — externally tagged:
```rust
#[derive(Serialize, Deserialize)]
enum Event {
    UserCreated(User),
    OrderPlaced { id: u64 },
}

// JSON:
// {"UserCreated": {"id": 1, "name": "Alice"}}
// {"OrderPlaced": {"id": 42}}
```

Other forms:
```rust
#[serde(tag = "type")]                                    // internally tagged
#[serde(tag = "type", content = "data")]                  // adjacently tagged
#[serde(untagged)]                                         // structural matching
```

Pick based on the JSON shape your API needs. `tag = "type"` is the most common in API design.

### 2.4 Serde with Axum

Axum's `Json<T>` extractor and response work whenever `T: Serialize` / `T: Deserialize`:
```rust
async fn create_user(Json(req): Json<CreateRequest>) -> Json<User> { ... }
```

The serialization happens at the boundary; everything inside is normal Rust types.

### 2.5 Other formats

```rust
let toml: String = toml::to_string(&config)?;       // toml crate
let yaml: String = serde_yaml::to_string(&v)?;       // serde_yaml
let bin: Vec<u8> = bincode::serialize(&x)?;          // bincode
```

Same `Serialize`/`Deserialize` derives work for all of them.

---

## 3. Tracing — structured logging

`println!` is fine for tiny scripts. Production services use **`tracing`** — structured, leveled, async-aware logging.

```toml
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
```

### 3.1 Initialization

```rust
use tracing_subscriber::{EnvFilter, fmt};

fn main() {
    tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::from_default_env())   // controlled by RUST_LOG
        .with_target(true)
        .init();

    // ... rest of main ...
}
```

`RUST_LOG=info,my_app=debug,sqlx=warn cargo run` sets level globally and per-module.

### 3.2 Emitting events

```rust
use tracing::{info, warn, error, debug, trace};

info!("server starting on {}", addr);
warn!(retry_count = 3, "request will retry");
error!(err = ?e, user_id = id, "failed to process");
```

Three forms:
- positional: `info!("simple message")`
- formatted: `info!("user {} created", id)` — like `println!`
- structured: `info!(user_id = id, action = "create", "user created")` — fields as KV pairs

The structured form is the powerful one. Log aggregators index fields, not just text.

### 3.3 Spans — context propagation

A **span** represents a unit of work. Events emitted inside a span are tagged with its context:

```rust
use tracing::{info, info_span};

fn handle_request(req_id: u64) {
    let span = info_span!("request", request_id = req_id);
    let _enter = span.enter();
    info!("started");
    process();
    info!("finished");
}
```

Both `info!` calls now carry `request_id = ...` automatically. With JSON output, log aggregators can filter all logs for one request trivially.

The `#[tracing::instrument]` attribute is the ergonomic way:
```rust
#[tracing::instrument(skip(state))]
async fn list_users(state: &AppState, page: u32) -> Result<Vec<User>> {
    info!("fetching users");
    state.repo.list(page).await
}
```

Every call enters a span named `list_users` with `page` as a recorded field. `skip(state)` excludes the (huge, debug-noisy) state from the span fields.

### 3.4 Async-aware

`tracing` correctly preserves spans across `.await` points — unlike `log` (which uses thread-local context, broken by async). For async code, **always use `tracing`**, not `log`.

### 3.5 Layering and JSON output

```rust
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

tracing_subscriber::registry()
    .with(EnvFilter::from_default_env())
    .with(tracing_subscriber::fmt::layer().json())
    .init();
```

Outputs JSON lines, one per event. Ship to Splunk / Loki / Datadog / etc.

### 3.6 Distributed tracing

`tracing-opentelemetry` integrates with OpenTelemetry. Spans become OpenTelemetry spans → distributed tracing across services.

---

## 4. Configuration management

A pragmatic pattern: a typed `Config` struct, loaded once, passed via state.

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize, Clone)]
pub struct Config {
    pub database_url: String,
    pub server_port: u16,
    pub log_level: String,
    #[serde(default = "default_max_conn")]
    pub max_connections: u32,
}

fn default_max_conn() -> u32 { 10 }

impl Config {
    pub fn from_env() -> anyhow::Result<Self> {
        // simple manual loader; for layered config, use `figment` or `config` crate
        Ok(Self {
            database_url: std::env::var("DATABASE_URL")?,
            server_port: std::env::var("SERVER_PORT").unwrap_or_else(|_| "3000".into()).parse()?,
            log_level: std::env::var("LOG_LEVEL").unwrap_or_else(|_| "info".into()),
            max_connections: std::env::var("MAX_CONNECTIONS").unwrap_or_else(|_| "10".into()).parse()?,
        })
    }
}
```

For richer needs (multiple files, layered overrides, validation), the `figment` and `config` crates handle it.

Inject into `AppState` once at startup; pass everywhere via `State<AppState>`.

---

## 5. Graceful shutdown

A production server should drain in-flight requests on SIGTERM.

```rust
use tokio::signal;

async fn shutdown_signal() {
    let ctrl_c = async {
        signal::ctrl_c().await.expect("failed to install ctrl-c handler");
    };

    #[cfg(unix)]
    let terminate = async {
        signal::unix::signal(signal::unix::SignalKind::terminate())
            .expect("failed to install signal handler")
            .recv().await;
    };

    #[cfg(not(unix))]
    let terminate = std::future::pending::<()>();

    tokio::select! {
        _ = ctrl_c => {},
        _ = terminate => {},
    }
}

// in main:
let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
axum::serve(listener, app)
    .with_graceful_shutdown(shutdown_signal())
    .await?;
```

`with_graceful_shutdown` stops accepting new connections, lets in-flight ones finish, then exits. Pair with Kubernetes `terminationGracePeriodSeconds` long enough to drain.

---

## 6. Health checks and metrics

For Kubernetes / load balancer health probes:

```rust
async fn health() -> impl IntoResponse {
    StatusCode::OK
}

async fn readiness(State(state): State<AppState>) -> impl IntoResponse {
    match sqlx::query!("SELECT 1 as ok").fetch_one(&state.pool).await {
        Ok(_) => StatusCode::OK,
        Err(_) => StatusCode::SERVICE_UNAVAILABLE,
    }
}

let app = Router::new()
    .route("/health", get(health))
    .route("/ready", get(readiness))
    // ... other routes ...
    ;
```

For metrics, the `metrics` + `metrics-exporter-prometheus` crates give you a `/metrics` endpoint compatible with Prometheus:
```rust
use metrics::{counter, histogram};

counter!("requests_total", 1, "method" => "GET", "path" => "/users");
histogram!("request_duration_seconds", elapsed.as_secs_f64());
```

---

## 7. Validation

The `validator` crate integrates with serde:

```rust
use serde::Deserialize;
use validator::Validate;

#[derive(Deserialize, Validate)]
struct CreateUserRequest {
    #[validate(length(min = 1, max = 100))]
    name: String,
    #[validate(email)]
    email: String,
    #[validate(range(min = 0, max = 150))]
    age: u32,
}
```

Inside a handler:
```rust
async fn create(Json(req): Json<CreateUserRequest>) -> Result<Json<User>, AppError> {
    req.validate().map_err(|e| AppError::BadRequest(e.to_string()))?;
    // ... proceed ...
}
```

For consistent behavior, write a custom Axum extractor that validates on extract. Several libraries (`axum-valid`) provide this off the shelf.

---

## 8. Putting together a service skeleton

```
my-service/
├── Cargo.toml
└── src/
    ├── main.rs                ← bootstrap: tracing, config, state, server
    ├── config.rs               ← Config::from_env
    ├── error.rs                ← AppError + IntoResponse
    ├── state.rs                ← AppState
    ├── routes.rs               ← Router::build()
    ├── handlers/
    │   ├── mod.rs
    │   ├── users.rs
    │   └── health.rs
    ├── services/
    │   └── user_service.rs
    └── repo/
        └── user_repo.rs
```

Bootstrap pattern:
```rust
// main.rs
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 1. Init logging
    tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::from_default_env())
        .json()
        .init();

    // 2. Load config
    let config = Config::from_env()?;

    // 3. Init resources (DB pool, HTTP clients, etc.)
    let db = sqlx::PgPool::connect(&config.database_url).await?;
    sqlx::migrate!().run(&db).await?;

    // 4. Build state and services
    let user_repo = UserRepo::new(db.clone());
    let user_service = UserService::new(user_repo);

    let state = AppState { config: config.clone(), user_service };

    // 5. Build router
    let app = routes::build(state);

    // 6. Serve with graceful shutdown
    let listener = tokio::net::TcpListener::bind(format!("0.0.0.0:{}", config.server_port)).await?;
    tracing::info!(port = config.server_port, "server started");
    axum::serve(listener, app)
        .with_graceful_shutdown(shutdown_signal())
        .await?;
    Ok(())
}
```

Same shape every time. Add features (Prometheus, gRPC, message broker integration) as more steps in the bootstrap.

---

## 9. Anti-patterns and tips

- **Fat handlers** — handlers doing DB queries directly, business logic, error rendering. Split into service + repo.
- **`unwrap()` in handlers** — converts a recoverable error into a panic, which Axum catches and turns into 500 *but with no useful body*. Use `?` and an `AppError`.
- **Holding `Mutex` across `.await`** — use `tokio::sync::Mutex`. Or, better, restructure so the lock is short-lived.
- **`Arc<RwLock<HashMap<K, V>>>` for hot caches** — fine for occasional access; for high-contention, use `dashmap` (sharded concurrent map).
- **Logging without tracing** — async breaks `log`'s context. Always use `tracing` in async code.
- **Blocking the executor** — never call sync I/O or long CPU work in an async handler. Use `tokio::fs`, `tokio::task::spawn_blocking`, or restructure.

---

## 10. Try this

1. Take the Axum app from Module 24. Add `tracing-subscriber` and `tracing::info!` at request entry points. Filter via `RUST_LOG`.
2. Add a `Config` struct loaded from env vars. Pass it via `AppState`.
3. Wire in `with_graceful_shutdown`. Send SIGTERM and verify in-flight requests finish.
4. Add a `/metrics` endpoint with a per-endpoint `counter!`. Hit it; verify the values.
5. Refactor a handler that has business logic into handler → service → repo. Test the service with a stub repo.

---

**Next:** [Module 27 — Reading large Rust codebases](./27-reading-large-codebases.md)
