# Module 19b — Async Deep Dive

> Goal: understand what futures *actually* are. `Pin`/`Unpin`, the executor's role, when polling actually happens, structured concurrency patterns, cancellation, and the subtle bugs that come with async. After this module you can read async-heavy code (Tokio internals, async traits, custom futures) and write correct cancellation-safe code.

This supplements [Module 19](./19-async-tokio.md). Read that first.

---

## 1. What a `Future` actually is

```rust
trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

enum Poll<T> {
    Ready(T),
    Pending,
}
```

Three things to internalize:

1. **A future is a state machine.** It tracks where it is, what's been computed, what's still pending.
2. **Polling drives it.** Someone (the executor) calls `poll`. The future either returns `Ready(value)` and is done, or `Pending` (try again later).
3. **The future, not the runtime, decides when to retry.** It registers a *waker* with whatever it's waiting on. When the operation can make progress, the waker is called, and the future is re-polled.

When you write `async fn`, the compiler synthesizes this state machine:

```rust
async fn fetch() -> Response {
    let conn = open_connection().await;
    let req = build_request();
    let resp = conn.send(req).await;
    resp
}
```

becomes (conceptually):

```rust
enum FetchState {
    Start,
    AwaitingConn(impl Future<Output = Connection>),
    AwaitingResp(Connection, impl Future<Output = Response>),
    Done,
}

impl Future for FetchState {
    type Output = Response;
    fn poll(self: Pin<&mut Self>, cx: &mut Context) -> Poll<Response> {
        loop {
            match &mut *self {
                FetchState::Start => {
                    let f = open_connection();
                    *self = FetchState::AwaitingConn(f);
                }
                FetchState::AwaitingConn(f) => {
                    let conn = ready!(f.poll(cx));   // returns Pending if not ready
                    let req = build_request();
                    let f = conn.send(req);
                    *self = FetchState::AwaitingResp(conn, f);
                }
                FetchState::AwaitingResp(_, f) => {
                    let resp = ready!(f.poll(cx));
                    *self = FetchState::Done;
                    return Poll::Ready(resp);
                }
                FetchState::Done => panic!("polled after completion"),
            }
        }
    }
}
```

Real generated code is messier, but that's the shape. Each `.await` is a possible suspension point — a transition between states.

---

## 2. `Pin` and `Unpin`

The state-machine struct may contain references to its *own* fields. After the state machine is created, moving it (changing its address) would invalidate those self-references.

`Pin<&mut T>` is a wrapper that **promises the inner T won't be moved**. Method calls that require self-stability ask for `Pin<&mut Self>`.

You almost never write `Pin` directly. You see it in:
- `Future::poll`'s receiver (`self: Pin<&mut Self>`).
- Trait-object boxes — `Pin<Box<dyn Future<Output = T>>>`.
- Stream APIs.

### 2.1 `Unpin` — the "I don't need pinning" trait

Most types implement `Unpin` automatically. They can be moved freely; pinning is a no-op for them. Only types that *might* be self-referential aren't `Unpin`. `async fn` futures are not `Unpin` (the compiler-generated state machines might be self-referential).

Practical impact: you can pin most things on the stack with `tokio::pin!`:
```rust
let f = some_async_fn();
tokio::pin!(f);
f.poll(cx);
```

Or box-pin them: `Box::pin(future)` — heap allocation but always safe to move.

### 2.2 When does `Pin` matter to you

Three cases:
1. **Implementing `Future` by hand** — you'll handle `Pin<&mut Self>` directly.
2. **Storing futures in a struct** — `BoxFuture<'a, T>` is a common alias for `Pin<Box<dyn Future<Output = T> + Send + 'a>>`.
3. **Using `select!` / streams** — sometimes need `tokio::pin!`.

For everyday async, `Pin` is invisible. The compiler arranges everything.

---

## 3. The executor — what it actually does

A runtime (Tokio, async-std, smol) provides the executor. Its job:

1. Maintain a queue of "ready" tasks.
2. Pop tasks; poll them.
3. If a task returns `Pending`, set it aside until its waker fires.
4. Drive I/O readiness (epoll/kqueue/IOCP) and timers; on completion, wake the relevant tasks.
5. Repeat.

In Tokio's multi-threaded mode, this happens in parallel — multiple worker threads each have their own task queue and steal from each other when idle.

Tasks (top-level futures) are pinned, polled, and the executor advances them across `.await` points. Each `.await` is a yield: if the inner future is `Pending`, the task pauses, and the executor moves on.

### 3.1 What gets a `Waker`

Every poll receives a `Context` which carries a `Waker`. When the future returns `Pending`, it must arrange that the waker is called when progress can be made — typically by stashing the waker in some "I'll wake you when ready" registry (the I/O driver's epoll registration, the timer wheel, a channel's wake-list, etc.).

You don't usually wire this up. `tokio::time::sleep`, `TcpStream::read`, channels — they all do it for you.

### 3.2 The cooperative model

Async Rust is **cooperative**. A task only yields at `.await` points. If you write:
```rust
async fn busy() {
    loop {
        do_cpu_work();             // never yields
    }
}
```
…a single task ties up its worker thread forever. Other tasks on that worker can't progress.

Solutions:
- Insert `tokio::task::yield_now().await` in long CPU loops.
- Use `tokio::task::spawn_blocking(|| ...)` to push CPU work to a separate pool.
- Restructure to be I/O-bound (most async services are).

---

## 4. `select!` and cancellation safety

`tokio::select!` polls multiple futures and acts on the first to complete. The losers are **dropped mid-poll** — i.e. cancelled.

```rust
tokio::select! {
    result = network_call() => handle(result),
    _ = tokio::time::sleep(Duration::from_secs(1)) => log_timeout(),
}
```

If the timeout wins, `network_call()`'s future is dropped. Whatever it was doing — half-sent request, partial state — is gone.

### 4.1 Cancellation safety

A future is **cancel-safe** if dropping it mid-flight leaves no broken state. Key examples:
- **`tokio::time::sleep`** — cancel-safe. Drop and forget.
- **`tokio::net::TcpStream::read`** — cancel-safe. Doesn't lose data already in the OS buffer.
- **`tokio::sync::Mutex::lock`** — cancel-safe. If you cancel before acquiring, no lock is held.
- **`tokio::sync::mpsc::Receiver::recv`** — **NOT** cancel-safe in some cases. If the receiver pulled a value but cancellation drops the future before you process it, the value is **lost**.

For the not-cancel-safe ones, don't use them inside `select!` — or use a different API. `mpsc::Receiver::recv` has a documented note about cancel safety.

### 4.2 Patterns

**Bounded retry with timeout**:
```rust
async fn with_timeout<F: Future>(f: F, dur: Duration) -> Result<F::Output, ()> {
    tokio::select! {
        result = f => Ok(result),
        _ = tokio::time::sleep(dur) => Err(()),
    }
}
```

**Race with a cancellation token**:
```rust
use tokio_util::sync::CancellationToken;

let token = CancellationToken::new();
let token_clone = token.clone();

let task = tokio::spawn(async move {
    tokio::select! {
        _ = do_work() => {}
        _ = token_clone.cancelled() => {
            // cleanup
        }
    }
});

// later:
token.cancel();
task.await.unwrap();
```

`CancellationToken` is cancel-safe and propagates well across nested tasks — much better than carrying an explicit `Arc<AtomicBool>`.

---

## 5. Structured concurrency — `JoinSet`, `tokio::join!`, `try_join!`

The discipline: tasks should have clear scope and lifetime. When a function returns, all its sub-tasks should be done (or cleanly cancelled).

### 5.1 `tokio::join!` — multiple known futures

```rust
let (a, b, c) = tokio::join!(fetch_a(), fetch_b(), fetch_c());
```

All three run concurrently; result is `(A, B, C)`. Total time = max of the three. If one panics, the others continue (then `join!` propagates the panic). If you cancel the outer future, all three are dropped.

### 5.2 `tokio::try_join!` — short-circuit on first error

```rust
let (a, b) = tokio::try_join!(fetch_a(), fetch_b())?;
```

If either returns `Err`, the other is cancelled and the error propagates. Useful for "all-or-nothing" parallel work.

### 5.3 `JoinSet` — dynamic set of tasks

```rust
use tokio::task::JoinSet;

let mut set = JoinSet::new();
for url in urls {
    set.spawn(fetch(url));
}

while let Some(res) = set.join_next().await {
    match res {
        Ok(body) => println!("{}", body),
        Err(e) => eprintln!("task failed: {}", e),
    }
}
```

`JoinSet` runs N tasks concurrently. Calling `set.abort_all()` or letting it drop cancels remaining tasks. Use it for fan-out-with-bounded-concurrency: spawn up to N at once via a semaphore.

### 5.4 `FuturesUnordered` — combinator-style

```rust
use futures::stream::{StreamExt, FuturesUnordered};

let mut futs = FuturesUnordered::new();
for url in urls { futs.push(fetch(url)); }

while let Some(result) = futs.next().await {
    println!("{:?}", result);
}
```

Same idea as `JoinSet` but doesn't spawn — runs in the current task. Lighter, but you can't await individual results separately.

---

## 6. Async streams

A `Stream` is the async equivalent of `Iterator`:

```rust
trait Stream {
    type Item;
    fn poll_next(self: Pin<&mut Self>, cx: &mut Context) -> Poll<Option<Self::Item>>;
}
```

Same pattern: poll yields `Some(item)` (got one), `None` (done), or `Pending` (wait).

The `futures` crate provides combinators (`map`, `filter`, `take`, `for_each`, `collect`, `chunks`, `buffer_unordered`, ...) and `tokio_stream` provides Tokio integrations.

```rust
use tokio_stream::{StreamExt, wrappers::ReceiverStream};

let (tx, rx) = tokio::sync::mpsc::channel(10);
let stream = ReceiverStream::new(rx)
    .filter(|x: &i32| *x > 0)
    .map(|x| x * 2)
    .take(5);

while let Some(value) = stream.next().await { ... }
```

Streams are everywhere in async services — Kafka consumers, file streams, paginated API consumers.

### 6.1 `async-stream` for ergonomic creation

```rust
use async_stream::stream;

fn count() -> impl Stream<Item = u32> {
    stream! {
        for i in 0..10 {
            yield i;
            tokio::time::sleep(Duration::from_millis(100)).await;
        }
    }
}
```

`stream!` lets you write streams with `yield` syntax inside an async block. Much easier than implementing `Stream` by hand.

---

## 7. `async fn` in traits — the details

Native `async fn` in traits stabilized in Rust 1.75:

```rust
trait UserRepository {
    async fn find(&self, id: u64) -> Option<User>;
}
```

Caveats:
- The **return type is anonymous** (compiler-generated). You can't write the type out.
- For **`dyn UserRepository`** trait objects, you need explicit `Box<dyn ...>`-returning methods or the `#[async_trait]` macro.
- For **bounds** on the returned future (`Send`, `Sync`, `'static`), there's friction. `RPITIT` (return-position `impl Trait` in trait) is what's actually happening, and adding `+ Send` to the auto-trait set isn't ergonomic yet.

The `async-trait` macro is still common because it produces `Box<dyn Future + Send>` — boxed futures have well-defined types you can name and send across thread boundaries:

```rust
#[async_trait::async_trait]
trait UserRepository: Send + Sync {
    async fn find(&self, id: u64) -> Option<User>;
}
```

For real services with traits used as `dyn` or stored in collections, `#[async_trait]` is still pragmatic. For internal traits used only with generics, native async fn is fine.

### 7.1 The `+ Send` problem

A future returned from an `async fn` may or may not be `Send` depending on what it captures. If you spawn it on Tokio's multi-threaded runtime, it must be `Send`. The compiler usually figures this out automatically, but you can hit subtle bugs:

```rust
async fn might_have_rc() {
    let r = std::rc::Rc::new(5);     // Rc is not Send
    something().await;                // captures r across await point
    println!("{}", r);
}
// the returned future is NOT Send
```

If you try to spawn this on multi-threaded Tokio, you'll get an error. Fix: don't hold non-Send types across `.await`; or use `Arc` instead of `Rc`.

---

## 8. Locks and channels — async vs sync

The choice:

| Sync (`std::sync`) | Async (`tokio::sync`) |
|---|---|
| `Mutex`, `RwLock` | `Mutex`, `RwLock` |
| blocks the OS thread | parks the task |
| OK if held briefly, never across `.await` | OK to hold across `.await` |

**Rule: don't hold a `std::sync::Mutex` across `.await`.** That blocks the executor thread; other tasks can't progress.

```rust
let g = std::sync::Mutex::lock(&m).unwrap();
some_async().await;     // BAD — holds OS-thread lock across yield
```

Either:
- Use `tokio::sync::Mutex` (async-aware).
- Restructure so the guard drops before `.await`.

### 8.1 Channel choices

`tokio::sync` provides:
- **`mpsc`** — multi-producer, single-consumer. Bounded or unbounded.
- **`oneshot`** — one-shot, one-value, one-consumer. Used for "RPC reply" patterns.
- **`broadcast`** — multi-consumer; every message goes to every subscriber.
- **`watch`** — single value cached; consumers always see the latest. Good for "current config" / "live state" propagation.
- **`Notify`** — bare wakeup primitive.

For bounded queues across many producers / many consumers, the `flume` and `crossbeam-channel` crates are options.

---

## 9. Common subtle bugs

### 9.1 Forgetting `.await`

```rust
some_async_fn();           // returns a Future; the function NEVER RUNS
```

The compiler usually warns ("unused implementer of Future" lint), but check that your code calls `.await` or hands the future to `tokio::spawn`.

### 9.2 Holding a `Mutex` across `.await`

Subtle: you can deadlock yourself if any future polled in the same task tries to acquire the same lock.

### 9.3 `Drop` on a future that holds a lock

Dropping a future cancels it. If it was holding a lock at the time of cancellation, the lock is released — but any state mid-modification is left in whatever inconsistent state. Cancel-safety again.

### 9.4 Spawning vs awaiting

```rust
tokio::spawn(work());          // runs concurrently; ignored if you don't .await the JoinHandle
work().await;                   // runs sequentially; result returned to caller
```

If you spawn but never `.await` the handle, the task runs in the background. Useful for fire-and-forget. Errors in spawned tasks need `task.await` to surface — otherwise they're silently dropped.

### 9.5 Async-recursive functions

Direct recursion in an async fn is error-prone (the future contains itself, recursive size). Box the recursion:
```rust
fn recursive(n: u32) -> futures::future::BoxFuture<'static, u32> {
    Box::pin(async move {
        if n == 0 { return 0; }
        recursive(n - 1).await + n
    })
}
```

Or restructure iteratively.

---

## 10. Tokio runtime configuration

Default `#[tokio::main]` runs the multi-threaded runtime with worker threads = CPU count. Configure:

```rust
fn main() {
    let runtime = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .max_blocking_threads(512)              // for spawn_blocking
        .thread_name("my-app")
        .enable_all()                            // enable all I/O drivers + timer
        .build()
        .unwrap();

    runtime.block_on(async { /* main logic */ });
}
```

Or single-threaded (`new_current_thread`) for embedded / single-core. Multi-threaded is the default for servers.

`max_blocking_threads` matters if you use `spawn_blocking` heavily; default is 512. Saturating it queues tasks. Too high wastes resources.

---

## 11. Tracing in async — the right way

`tracing` (Module 26) is async-aware: spans propagate across `.await` correctly. `log` is not — use `tracing` for any async code.

`#[instrument]` is your friend:
```rust
#[tracing::instrument(skip(state, body))]
async fn handle(state: &State, body: Body) -> Response {
    info!("processing");
    do_work().await;
    info!("done");
}
```

Every call enters a span; events emitted within (including from `.await`-ed children) carry the span context.

---

## 12. Profiling async code

`tokio-console` is a real-time inspector for Tokio runtimes. It shows live tasks, time spent, channel state, contention. Useful when:
- Tasks are mysteriously slow.
- Channel queues are growing.
- Tasks are stuck.

Enable in your binary:
```toml
[dependencies]
console-subscriber = "0.4"
```
```rust
#[tokio::main]
async fn main() {
    console_subscriber::init();
    // ... rest ...
}
```

Run `tokio-console` separately; connect to your app. Real-time dashboard.

For broader profiling, `perf` or `cargo flamegraph` work on async binaries the same as sync ones.

---

## 13. Try this

1. Write a custom `Future` that resolves after a fixed number of polls. Implement `poll` by hand.
2. Use `tokio::select!` with a long-running future and a `CancellationToken`. Verify the long-running future is dropped on cancel.
3. Build a fan-out with bounded concurrency (`Semaphore` + `JoinSet` + `Arc`). Run 1000 simulated requests with concurrency 50.
4. Demonstrate the "non-Send future" error: hold an `Rc` across `.await` and try to `tokio::spawn` it.
5. Trace through `cargo expand` of an `async fn` to see the generated state machine.

---

**Back to:** [Module 19 — Async, futures, Tokio](./19-async-tokio.md)
