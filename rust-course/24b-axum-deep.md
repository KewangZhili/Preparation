# Module 24b — Axum Deep Dive

> Goal: build serious Axum services. Tower middleware in detail, custom extractors, websockets, server-sent events, gRPC with Tonic. After this you're equipped for production Rust web services.

This supplements [Module 24](./24-axum-web.md). Read that first.

---

## 1. Tower in depth — the middleware abstraction

Axum is a thin layer over **Tower**, which models everything as a `Service` — an async function from request to response:

```rust
trait Service<Request> {
    type Response;
    type Error;
    type Future: Future<Output = Result<Self::Response, Self::Error>>;

    fn poll_ready(&mut self, cx: &mut Context) -> Poll<Result<(), Self::Error>>;
    fn call(&mut self, req: Request) -> Self::Future;
}
```

Every Axum router is a `Service<Request<Body>>`. Every middleware is a `Layer` that wraps a service into another service. This composability is the whole appeal.

### 1.1 Common Tower middlewares

`tower-http` ships standard pieces:

```rust
use tower_http::{
    trace::TraceLayer,
    timeout::TimeoutLayer,
    compression::CompressionLayer,
    cors::CorsLayer,
    limit::RequestBodyLimitLayer,
    services::ServeDir,
    set_header::SetResponseHeaderLayer,
    catch_panic::CatchPanicLayer,
    request_id::{MakeRequestUuid, SetRequestIdLayer, PropagateRequestIdLayer},
};

let app = Router::new()
    .route("/api/users", get(list_users))
    .layer(TraceLayer::new_for_http())                              // request/response logs
    .layer(CorsLayer::permissive())                                  // CORS
    .layer(CompressionLayer::new())                                   // gzip / br response compression
    .layer(TimeoutLayer::new(Duration::from_secs(10)))               // timeout
    .layer(RequestBodyLimitLayer::new(1024 * 1024))                  // 1MB body limit
    .layer(CatchPanicLayer::new())                                    // turn panics into 500
    .layer(SetRequestIdLayer::new("x-request-id".parse().unwrap(), MakeRequestUuid))
    .layer(PropagateRequestIdLayer::new("x-request-id".parse().unwrap()));
```

Layer order: each `.layer(L)` wraps everything before it. Read **bottom-to-top**: the last layer added is the *outermost* (request hits it first; response leaves it last).

A common ordering:
1. Tracing / request ID — outermost so they wrap everything.
2. Compression.
3. Timeout.
4. Body limit.
5. Authentication.
6. Catch panic — innermost so panics anywhere bubble to a 500.

### 1.2 Conditional middleware per-route

```rust
let app = Router::new()
    .route("/public", get(public))
    .route("/private", get(private).layer(auth_layer()))    // only /private is authed
    .route("/admin", get(admin).layer(admin_layer()));
```

Layers attached to a single route apply only to that route.

### 1.3 Writing custom middleware — `axum::middleware::from_fn`

```rust
use axum::{
    middleware::{self, Next},
    extract::Request,
    response::Response,
    http::StatusCode,
};

async fn auth_middleware(
    headers: HeaderMap,
    req: Request,
    next: Next,
) -> Result<Response, StatusCode> {
    let token = headers.get("Authorization")
        .and_then(|v| v.to_str().ok())
        .ok_or(StatusCode::UNAUTHORIZED)?;

    if !validate_token(token) { return Err(StatusCode::UNAUTHORIZED); }
    Ok(next.run(req).await)
}

let app = Router::new()
    .route("/", get(home))
    .layer(middleware::from_fn(auth_middleware));
```

`from_fn` takes a closure-like async function. The function can:
- Inspect / mutate the request.
- Call `next.run(req).await` to continue.
- Skip the rest by returning a response without calling `next`.
- Inspect / mutate the response after.

For middleware that needs state, use `from_fn_with_state`.

### 1.4 ServiceBuilder for compact stacks

```rust
use tower::ServiceBuilder;

let middleware = ServiceBuilder::new()
    .layer(TraceLayer::new_for_http())
    .layer(TimeoutLayer::new(Duration::from_secs(10)))
    .layer(CompressionLayer::new());

let app = Router::new()
    .route("/", get(home))
    .layer(middleware);
```

`ServiceBuilder` is a fluent way to compose multiple layers. The order is **top-down** here (first listed = outermost). A bit less surprising than the `.layer()`-chain reversal.

---

## 2. Custom extractors

Extractors are how you pull typed data out of the request. Build your own when you need typed access to a header, an authenticated user, etc.

### 2.1 Implementing `FromRequestParts`

If your extractor doesn't consume the body:

```rust
use axum::{extract::FromRequestParts, http::request::Parts, http::StatusCode};

pub struct UserId(pub u64);

impl<S> FromRequestParts<S> for UserId
where S: Send + Sync,
{
    type Rejection = (StatusCode, &'static str);

    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        let token = parts.headers.get("X-User-Id")
            .and_then(|v| v.to_str().ok())
            .and_then(|s| s.parse().ok())
            .ok_or((StatusCode::UNAUTHORIZED, "missing or invalid user id"))?;
        Ok(UserId(token))
    }
}
```

Use:
```rust
async fn handler(UserId(id): UserId) {
    // id is a u64
}
```

### 2.2 `FromRequest` — for body-consuming extractors

`Json<T>` consumes the body. To write your own body-consuming extractor:

```rust
use axum::{extract::FromRequest, body::Body, http::Request};

pub struct ValidatedJson<T>(pub T);

impl<T, S> FromRequest<S> for ValidatedJson<T>
where
    T: DeserializeOwned + Validate,
    S: Send + Sync,
{
    type Rejection = AppError;

    async fn from_request(req: Request<Body>, state: &S) -> Result<Self, Self::Rejection> {
        let Json(value): Json<T> = Json::from_request(req, state).await
            .map_err(|e| AppError::BadRequest(e.to_string()))?;
        value.validate().map_err(|e| AppError::BadRequest(e.to_string()))?;
        Ok(ValidatedJson(value))
    }
}
```

Now `ValidatedJson<CreateRequest>` extracts and validates in one step.

### 2.3 Extracting state with custom logic

```rust
struct CurrentUser { id: u64, name: String }

impl FromRequestParts<AppState> for CurrentUser {
    type Rejection = StatusCode;

    async fn from_request_parts(parts: &mut Parts, state: &AppState) -> Result<Self, Self::Rejection> {
        let token = parts.headers.get("Authorization")
            .and_then(|v| v.to_str().ok()).ok_or(StatusCode::UNAUTHORIZED)?;
        let claims = state.auth.verify(token).await
            .map_err(|_| StatusCode::UNAUTHORIZED)?;
        Ok(CurrentUser { id: claims.sub, name: claims.name })
    }
}

async fn me(user: CurrentUser) -> String {
    format!("hello {}", user.name)
}
```

Authentication and authorization can be encoded as extractors — handlers that take `CurrentUser` are implicitly authed; handlers that don't aren't. Type-driven security.

---

## 3. Streaming responses

For large responses or progressive output, return a stream:

```rust
use axum::body::Body;
use futures::stream::{self, Stream};

async fn streaming() -> impl IntoResponse {
    let stream = stream::iter([
        Ok::<_, std::io::Error>(b"hello\n".to_vec()),
        Ok(b"world\n".to_vec()),
    ]);
    Body::from_stream(stream)
}
```

Or for a real source:
```rust
async fn download() -> impl IntoResponse {
    let file = tokio::fs::File::open("/big/file").await.unwrap();
    let stream = tokio_util::io::ReaderStream::new(file);
    Body::from_stream(stream)
}
```

Backpressure works correctly — Axum/Tokio only pull from the stream as fast as the client can receive.

---

## 4. Server-Sent Events (SSE)

For one-way real-time push (live notifications, dashboard updates):

```rust
use axum::response::sse::{Event, KeepAlive, Sse};
use futures::stream::{self, Stream};
use std::time::Duration;

async fn events() -> Sse<impl Stream<Item = Result<Event, Infallible>>> {
    let stream = stream::iter(vec![
        Ok(Event::default().data("hello")),
        Ok(Event::default().data("world")),
    ]);
    Sse::new(stream).keep_alive(KeepAlive::default())
}

let app = Router::new().route("/events", get(events));
```

Browsers consume this with `EventSource("/events")`. Simple, HTTP-based, reconnects automatically. Use SSE when you don't need bidirectional (like WebSockets do).

---

## 5. WebSockets

```rust
use axum::extract::ws::{Message, WebSocket, WebSocketUpgrade};
use axum::response::IntoResponse;

async fn ws_handler(ws: WebSocketUpgrade) -> impl IntoResponse {
    ws.on_upgrade(handle_socket)
}

async fn handle_socket(mut socket: WebSocket) {
    while let Some(Ok(msg)) = socket.recv().await {
        match msg {
            Message::Text(t) => {
                let _ = socket.send(Message::Text(format!("echo: {}", t))).await;
            }
            Message::Close(_) => break,
            _ => {}
        }
    }
}

let app = Router::new().route("/ws", get(ws_handler));
```

Each connection runs in its own task. For broadcasting to many clients, use a `tokio::sync::broadcast` channel:

```rust
struct AppState {
    tx: tokio::sync::broadcast::Sender<String>,
}

async fn ws_handler(ws: WebSocketUpgrade, State(state): State<AppState>) -> impl IntoResponse {
    let mut rx = state.tx.subscribe();
    ws.on_upgrade(move |socket| handle_socket(socket, rx))
}

async fn handle_socket(mut socket: WebSocket, mut rx: tokio::sync::broadcast::Receiver<String>) {
    let (mut sender, mut receiver) = socket.split();

    let send_task = tokio::spawn(async move {
        while let Ok(msg) = rx.recv().await {
            if sender.send(Message::Text(msg)).await.is_err() { break; }
        }
    });

    let recv_task = tokio::spawn(async move {
        while let Some(Ok(_)) = receiver.next().await { /* ignore inbound */ }
    });

    let _ = tokio::join!(send_task, recv_task);
}
```

For chat-style apps, this is the structure. For larger needs, look at `socketioxide` or higher-level frameworks.

---

## 6. File uploads

```rust
use axum::extract::Multipart;

async fn upload(mut multipart: Multipart) -> Result<String, AppError> {
    while let Some(field) = multipart.next_field().await? {
        let name = field.name().unwrap_or("unknown").to_string();
        let data = field.bytes().await?;
        println!("got {}: {} bytes", name, data.len());
        // save to disk, S3, etc.
    }
    Ok("uploaded".into())
}
```

For very large files, stream the field instead of `bytes()`:
```rust
let mut stream = field.into_stream();
while let Some(chunk) = stream.next().await { ... }
```

Combine with `RequestBodyLimitLayer` to bound max upload size.

---

## 7. Static file serving

```rust
use tower_http::services::ServeDir;

let app = Router::new()
    .route("/api/users", get(list_users))
    .nest_service("/static", ServeDir::new("public"));
```

`ServeDir` is a Tower service. Files in `public/` are served at `/static/...`. Add `ServeFile::new("public/index.html")` for a SPA fallback.

For embedded assets (compile into the binary), the `rust-embed` crate is excellent.

---

## 8. gRPC with Tonic

When REST isn't enough — internal microservices, low-latency RPC, streaming — **Tonic** is the gRPC stack for Rust.

`Cargo.toml`:
```toml
[dependencies]
tonic = "0.12"
prost = "0.13"
tokio = { version = "1", features = ["full"] }

[build-dependencies]
tonic-build = "0.12"
```

`build.rs`:
```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    tonic_build::compile_protos("proto/user.proto")?;
    Ok(())
}
```

`proto/user.proto`:
```proto
syntax = "proto3";
package user;

service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc StreamUsers(StreamRequest) returns (stream User);
}

message GetUserRequest { uint64 id = 1; }
message User { uint64 id = 1; string name = 2; }
message StreamRequest {}
```

Server:
```rust
use tonic::{transport::Server, Request, Response, Status};

pub mod user {
    tonic::include_proto!("user");
}

use user::user_service_server::{UserService, UserServiceServer};
use user::{GetUserRequest, User as UserMsg};

#[derive(Default)]
struct MyUserService;

#[tonic::async_trait]
impl UserService for MyUserService {
    async fn get_user(&self, req: Request<GetUserRequest>) -> Result<Response<UserMsg>, Status> {
        let id = req.into_inner().id;
        Ok(Response::new(UserMsg { id, name: format!("user-{}", id) }))
    }

    type StreamUsersStream = ...;     // streaming reply type
    async fn stream_users(&self, _req: Request<StreamRequest>) -> Result<Response<Self::StreamUsersStream>, Status> {
        // ... return a stream
        todo!()
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let svc = UserServiceServer::new(MyUserService::default());
    Server::builder()
        .add_service(svc)
        .serve("0.0.0.0:50051".parse()?)
        .await?;
    Ok(())
}
```

Client:
```rust
let mut client = UserServiceClient::connect("http://localhost:50051").await?;
let resp = client.get_user(GetUserRequest { id: 1 }).await?;
println!("{:?}", resp.into_inner());
```

Tonic + gRPC's strengths: HTTP/2 multiplexing, streaming, tight binary encoding (Protobuf), generated clients in many languages.

---

## 8a. Combining Axum and Tonic

You can serve both REST and gRPC from one binary:

```rust
let rest = Router::new().route("/health", get(|| async { "OK" }));
let grpc = Server::builder().add_service(svc).into_router();   // tonic 0.12+

let app = rest.merge(grpc);
let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
axum::serve(listener, app).await?;
```

Useful when you want to expose gRPC for service-to-service calls but also have a REST surface for browsers / external clients.

---

## 9. Testing patterns

### 9.1 `oneshot` for request-level tests

```rust
use tower::ServiceExt;
use axum::body::Body;

#[tokio::test]
async fn returns_user() {
    let app = build_app();
    let response = app
        .oneshot(Request::builder().uri("/users/1").body(Body::empty()).unwrap())
        .await
        .unwrap();
    assert_eq!(response.status(), StatusCode::OK);
    let body = axum::body::to_bytes(response.into_body(), usize::MAX).await.unwrap();
    let user: User = serde_json::from_slice(&body).unwrap();
    assert_eq!(user.id, 1);
}
```

`oneshot` invokes the router synchronously. No real network; very fast.

### 9.2 Real server in tests

For end-to-end tests with a real port:
```rust
use axum_test::TestServer;            // axum-test crate

#[tokio::test]
async fn integration() {
    let app = build_app();
    let server = TestServer::new(app).unwrap();

    let response = server.get("/users/1").await;
    response.assert_status_ok();
    response.assert_json::<User>(&User { id: 1, name: "Alice".into() });
}
```

`axum-test` wraps the boilerplate of binding a port and making requests.

For Testcontainers + Postgres + Axum end-to-end, combine `testcontainers` + `axum-test`.

---

## 10. Performance tips

- **`Arc` for shared immutable state.** Cheap to clone; no contention.
- **Avoid `Mutex` in hot paths.** Per-request local state, message passing via channels, or `dashmap` for concurrent maps.
- **Stream large responses.** Don't load 1GB into memory before sending.
- **Connection pool sizing for DB.** Module 25.
- **`tokio::spawn_blocking` for unavoidable blocking** (file system, CPU-bound work).
- **`#[axum::debug_handler]`** during development — gives clearer errors when handler signature doesn't match Axum's expectations.

---

## 11. Production checklist

- [ ] `with_graceful_shutdown` on SIGTERM.
- [ ] `TraceLayer` + `tracing` for structured request logs.
- [ ] `RequestBodyLimitLayer` to bound input.
- [ ] `TimeoutLayer` per-request.
- [ ] `CompressionLayer` for response payloads.
- [ ] Health endpoints for K8s liveness / readiness.
- [ ] Prometheus metrics endpoint (via `metrics-exporter-prometheus`).
- [ ] CORS configured for your origins (not `permissive` in production).
- [ ] Auth middleware in front of protected routes.
- [ ] Error type implementing `IntoResponse` with consistent error JSON shape.
- [ ] Database connection pool configured (max connections, timeouts).
- [ ] Distributed tracing (OpenTelemetry) wired up.

---

## 12. Try this

1. Write a custom extractor `Authenticated<T>` that validates a JWT in `Authorization` header and yields the inner claim type.
2. Build an SSE endpoint that emits a counter every second. Connect from a browser or `curl -N`.
3. Build a WebSocket chat: many clients connect; each message is broadcast to all (use `tokio::sync::broadcast`).
4. Add a Tonic gRPC service alongside an existing Axum router. Run both on the same port.
5. Write an `oneshot`-style integration test for one endpoint with a mocked downstream.

---

**Back to:** [Module 24 — Axum Web](./24-axum-web.md)
