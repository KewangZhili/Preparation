# Module 19 — Async, Futures, Tokio

> Goal: write async Rust. Understand `async`/`await`, what a `Future` actually is, what an *executor* does, and how to use Tokio (the dominant async runtime). After this module you can build async network services and read async-heavy code.

This is the densest topic after ownership. Read carefully.

---

## 1. The shape of async Rust

Sync Rust:
```rust
fn read(path: &str) -> std::io::Result<String> {
    std::fs::read_to_string(path)        // blocks the thread
}
```

Async Rust:
```rust
async fn read(path: &str) -> std::io::Result<String> {
    tokio::fs::read_to_string(path).await
}
```

Two new bits:
- `async fn` — declares a function that returns a `Future`, not its eventual value directly.
- `.await` — waits for a future to complete.

**Async Rust requires a runtime** to run futures. The standard library defines the `Future` trait and `async`/`await` syntax; it does **not** ship an executor. You add **Tokio** (or `async-std`, `smol`) as a dependency.

---

## 2. What a future is

```rust
trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context) -> Poll<Self::Output>;
}

enum Poll<T> {
    Ready(T),
    Pending,
}
```

A `Future` is a state machine. The runtime calls `poll`. Either it returns `Poll::Ready(value)` (done!) or `Poll::Pending` (try again later, and the future has registered a "waker" so the runtime knows when to retry).

`async fn` desugars to a function returning a compiler-generated state-machine struct that implements `Future`. You almost never implement `Future` by hand; you use `async`/`await` and call other async APIs.

**Futures are lazy.** Calling `f()` on an `async fn f` doesn't *run* anything — it produces a future. You must `.await` it (inside an async context) or hand it to a runtime.

```rust
async fn hello() { println!("hi"); }

fn main() {
    let f = hello();     // doesn't print anything — f is a future, not started
    // ... you'd need a runtime to actually run f ...
}
```

---

## 3. Tokio — the standard runtime

Add to `Cargo.toml`:
```toml
tokio = { version = "1", features = ["full"] }
```

The simplest entry:
```rust
#[tokio::main]
async fn main() {
    let result = tokio::fs::read_to_string("Cargo.toml").await.unwrap();
    println!("{}", result);
}
```

`#[tokio::main]` rewrites your `main` into something like:
```rust
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        let result = tokio::fs::read_to_string("Cargo.toml").await.unwrap();
        println!("{}", result);
    });
}
```

`block_on(future)` runs the future to completion on the current thread, driving the executor.

For more control, build the runtime explicitly (number of worker threads, IO drivers, etc.). Most code uses the macro.

### 3.1 Tokio features

`features = ["full"]` enables everything; production code typically picks a subset:
- `rt-multi-thread` — multi-threaded executor (default).
- `macros` — `#[tokio::main]`, `tokio::select!`.
- `io-util` — async `Read`/`Write` traits.
- `net` — TCP/UDP.
- `fs` — async file I/O.
- `time` — `sleep`, `timeout`, etc.
- `sync` — async `Mutex`, channels, etc.

---

## 4. `async` and `await`

```rust
async fn fetch(url: &str) -> String {
    // ... pretend ...
    "result".to_string()
}

async fn handler() -> String {
    let a = fetch("a").await;          // await blocks (but doesn't block the thread!)
    let b = fetch("b").await;
    format!("{}-{}", a, b)
}
```

`.await` only works inside an `async` block (or async function). Outside, you must use a runtime to run the future.

Each `.await` is a *suspension point*: if the future returns `Pending`, this task yields control back to the executor. Other tasks run; when the future is ready, this one resumes.

The thread is **not blocked**. The thread runs other tasks in the meantime. That's the whole appeal — one thread can multiplex thousands of concurrent network connections.

### 4.1 Concurrent vs sequential

```rust
let a = fetch("a").await;       // runs to completion before b starts
let b = fetch("b").await;
```
That's *sequential*. To run both *concurrently*, use `tokio::join!`:

```rust
let (a, b) = tokio::join!(fetch("a"), fetch("b"));
```

Both futures are polled; both can make progress on the same thread. They complete independently, and `join!` waits for both. Total time = max of the two, not sum.

For dynamic-size sets:
```rust
let urls = vec!["a", "b", "c"];
let results: Vec<String> = futures::future::join_all(urls.iter().map(|u| fetch(u))).await;
```

(Requires the `futures` crate, often used alongside Tokio.)

### 4.2 `tokio::select!`

Race multiple futures; act on whichever completes first:

```rust
tokio::select! {
    msg = rx.recv() => println!("got msg: {:?}", msg),
    _   = tokio::time::sleep(Duration::from_secs(1)) => println!("timeout"),
}
```

Used heavily for timeouts, cancellation, and event loops.

---

## 5. Spawning tasks

`tokio::spawn(future)` schedules a future to run concurrently. Returns a `JoinHandle<T>`:

```rust
let handle = tokio::spawn(async {
    fetch("https://example.com").await
});
let body = handle.await.unwrap();
```

Spawned tasks run in parallel on the runtime's thread pool (multi-threaded mode) or interleaved on one thread (current-thread mode). The future must be `Send + 'static` to spawn on the multi-threaded runtime — same logic as `thread::spawn`.

Spawn a hundred tasks; the runtime distributes them across worker threads. This is how an async server handles thousands of connections on a small number of threads.

---

## 6. Async I/O — Tokio's APIs

```rust
use tokio::fs;
use tokio::net::TcpListener;
use tokio::io::{AsyncBufReadExt, AsyncReadExt, AsyncWriteExt, BufReader};

// File I/O
let s = fs::read_to_string("data.txt").await?;
fs::write("out.txt", s.as_bytes()).await?;

// TCP server
let listener = TcpListener::bind("127.0.0.1:8080").await?;
loop {
    let (mut socket, addr) = listener.accept().await?;
    tokio::spawn(async move {
        let mut buf = [0u8; 1024];
        let n = socket.read(&mut buf).await.unwrap();
        socket.write_all(&buf[..n]).await.unwrap();
    });
}
```

The shape is the same as sync I/O — but every call returns a future, and you `.await` it. Spawning a task per connection is cheap (a few KB) so the server scales without exploding the thread count.

---

## 7. Async traits

Async methods on traits became stable in Rust 1.75 (December 2023):

```rust
trait Greeter {
    async fn greet(&self) -> String;
}

struct Bob;
impl Greeter for Bob {
    async fn greet(&self) -> String { "hi from Bob".into() }
}
```

Before that, you used the `async-trait` crate which boxed the future:
```rust
#[async_trait::async_trait]
trait Greeter {
    async fn greet(&self) -> String;
}
```

You'll see both forms in real codebases for a while. The macro version still works.

There are some subtleties — return-position-impl-trait-in-trait (RPITIT) for traits with async methods has tradeoffs around `dyn Trait` compatibility. For most application code this doesn't matter; library authors care.

---

## 8. Sharing state between async tasks

Same problem as threads. Solutions:
- **`Arc<T>`** for shared *immutable* state.
- **`Arc<tokio::sync::Mutex<T>>`** — async-aware mutex. Don't hold across `.await` lightly; better than std Mutex (which would block the executor thread).
- **Channels** — `tokio::sync::mpsc`, `oneshot`, `broadcast`, `watch`.

```rust
use tokio::sync::mpsc;

let (tx, mut rx) = mpsc::channel::<String>(32);

tokio::spawn(async move {
    while let Some(msg) = rx.recv().await {
        println!("got {}", msg);
    }
});

tx.send("hi".to_string()).await.unwrap();
```

`mpsc::channel(capacity)` is bounded (back-pressure). `unbounded_channel` exists for when bounded doesn't fit.

`oneshot` — one value, one consumer. Used for "RPC reply" patterns.
`broadcast` — multi-consumer, every message goes to every subscriber.
`watch` — last-value-cached; consumers always see the latest.

---

## 9. The runtime under the hood (briefly)

A runtime has:
- A pool of worker threads.
- Per-thread (or shared) task queues.
- An I/O driver — registered with the OS (epoll on Linux, kqueue on macOS, IOCP on Windows) — that wakes tasks when their I/O is ready.
- A timer wheel for `tokio::time::sleep`.

`poll`'s `Context` carries a `Waker`. When the future returns `Pending`, the future is responsible for arranging that the waker gets called when the operation can make progress. The runtime then re-polls.

You don't write this machinery; you call existing async APIs and the wakers wire up automatically. Recognizing it explains why each `.await` returns control to the executor.

---

## 10. Common pitfalls

### 10.1 Holding `std::sync::Mutex` across `.await`

```rust
let mut guard = mutex.lock().unwrap();
some_async_op().await;             // BAD — holds OS-thread lock across yield
```

The executor thread is now stuck on whichever worker happened to run this task. Other tasks on that worker can't progress. Use `tokio::sync::Mutex` (async-aware) or restructure to drop the guard before awaiting.

### 10.2 Blocking the executor

`std::fs::read_to_string` blocks. If you call it inside async code, you starve the executor:

```rust
async fn slow() {
    let s = std::fs::read_to_string("file").await;     // not even valid — sync fn doesn't have .await
    let s = std::fs::read_to_string("file");           // blocks executor thread!
}
```

Either:
- Use `tokio::fs::*` (async file I/O), or
- Use `tokio::task::spawn_blocking(|| sync_work())` for CPU-bound or unavoidable blocking work — runs on a separate blocking-tasks pool.

### 10.3 `select!` cancellation

When `select!` picks a winner, it *drops* the other futures. They're cancelled mid-run. Make sure your operations are *cancel-safe* — restartable without losing state.

### 10.4 Pinning

Some futures need to be *pinned* (`Pin<Box<F>>` or `pin!(future)`) before they can be polled. The compiler tells you when. Most application code never writes `Pin` directly.

---

## 11. The future crate ecosystem

A few crates pair with Tokio constantly:

- **`futures`** — combinators over futures, streams. `join_all`, `try_join_all`, `FuturesUnordered`, etc.
- **`tower`** — middleware abstractions for services and clients. Used by `axum`, `tonic`.
- **`async-trait`** — the older async-trait macro; still ubiquitous.
- **`tracing`** — structured logging that respects async context (Module 26).
- **`reqwest`** — async HTTP client.
- **`tonic`** — gRPC.
- **`sqlx`** — async DB.

---

## 12. A worked example — concurrent fetcher with timeout

```rust
use std::time::Duration;
use tokio::time::timeout;

async fn fetch(url: &str) -> reqwest::Result<String> {
    reqwest::get(url).await?.text().await
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let urls = vec![
        "https://example.com",
        "https://www.rust-lang.org",
    ];

    let mut handles = Vec::new();
    for url in urls {
        let url = url.to_string();
        let h = tokio::spawn(async move {
            let result = timeout(Duration::from_secs(5), fetch(&url)).await;
            match result {
                Ok(Ok(body))  => println!("{}: {} bytes", url, body.len()),
                Ok(Err(e))    => eprintln!("{}: error {}", url, e),
                Err(_timeout) => eprintln!("{}: timed out", url),
            }
        });
        handles.push(h);
    }

    for h in handles { h.await?; }
    Ok(())
}
```

`timeout(duration, future)` wraps the future; returns `Err` if it doesn't finish in time. `tokio::spawn` runs the per-URL work concurrently. The whole thing runs on Tokio's worker threads.

---

## 13. Practical advice

- **Use `#[tokio::main]`** to start. Move to manual runtime construction only when you need to (e.g. in tests, embedded scenarios).
- **Don't mix sync and async** without thinking. Use `tokio::fs`, `tokio::net`, `tokio::sync` — not the `std` versions — inside async code.
- **`spawn_blocking` for CPU-bound or unavoidably-blocking work.**
- **Channels first.** Most concurrency problems are channel-shaped. Reach for `Arc<Mutex<T>>` only when channels don't fit.
- **Cancellation is everywhere.** A `select!` arm drops the loser; a dropped task is cancelled. Make your async code restart-safe.

---

## 14. Try this

1. Build a tiny TCP echo server that handles each connection in its own task. Use `tokio::net::TcpListener` and the `AsyncReadExt`/`AsyncWriteExt` extension traits.
2. Fan out `fetch(url)` for 100 URLs concurrently with `tokio::spawn`; collect the bodies into a `Vec<String>`. Order doesn't matter.
3. Wrap a function with `timeout(Duration::from_secs(2), op)`. What happens to `op` if the timeout fires? Is it killed cleanly?
4. Why is this bad?
   ```rust
   async fn work(m: Arc<Mutex<HashMap<String, i32>>>) {
       let mut g = m.lock().unwrap();
       g.insert("a".into(), 1);
       slow_async_op().await;
       g.insert("b".into(), 2);
   }
   ```
   Fix it.

---

**Next:** [Module 20 — Memory model and `unsafe`](./20-memory-and-unsafe.md)
