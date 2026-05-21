# Module 18 — Concurrency Basics: Threads, `Send`/`Sync`, Channels, Mutex

> Goal: write multi-threaded Rust correctly. Understand how the type system rules out data races at compile time. Use threads, `mpsc` channels, atomics, and `Mutex`/`RwLock` properly. The next module covers async; this one is about classic OS threads.

Rust calls this "fearless concurrency": the same rules that prevent dangling references prevent data races.

---

## 1. Threads

Spawning is straightforward:

```rust
use std::thread;
use std::time::Duration;

let handle = thread::spawn(|| {
    for i in 0..5 {
        println!("from spawned: {}", i);
        thread::sleep(Duration::from_millis(10));
    }
});

for i in 0..3 {
    println!("from main: {}", i);
    thread::sleep(Duration::from_millis(10));
}

handle.join().unwrap();          // wait for spawned thread to finish
```

`thread::spawn(f)` runs `f` on a new OS thread, returning a `JoinHandle<T>`. `handle.join()` waits and yields the closure's return value (as `Result` — `Err` if the thread panicked).

If the spawning thread (often `main`) finishes before the spawned thread, the spawned thread is **just abandoned** (not killed). Use `join()` if you need to wait.

### 1.1 Configuring threads

```rust
use std::thread;

let h = thread::Builder::new()
    .name("worker".to_string())
    .stack_size(2 * 1024 * 1024)    // 2 MB
    .spawn(|| { /* ... */ })?;
```

Useful for naming threads (visible in panic messages and debuggers) and tuning stack size.

---

## 2. The `move` keyword on closures

`thread::spawn` requires the closure to be `'static` — the spawned thread may outlive the scope that spawned it. Ordinary borrows from local variables won't satisfy this:

```rust
let v = vec![1, 2, 3];
thread::spawn(|| {
    println!("{:?}", v);            // ERROR — v doesn't live long enough
});
```

Fix: `move` the captures into the closure:
```rust
thread::spawn(move || {
    println!("{:?}", v);
});
// v moved; main can't use it anymore
```

If you need *both* main and the thread to use it, share via `Arc<T>` (Module 16):
```rust
let v = Arc::new(vec![1, 2, 3]);
let v2 = Arc::clone(&v);
thread::spawn(move || println!("{:?}", v2));
println!("{:?}", v);              // main's clone still valid
```

### 2.1 `thread::scope` (since Rust 1.63)

For threads that *don't* outlive the spawning scope, scoped threads borrow without `Arc`:

```rust
use std::thread;

let v = vec![1, 2, 3];
thread::scope(|s| {
    s.spawn(|| println!("{:?}", v));      // borrows &v — no move needed
    s.spawn(|| println!("len = {}", v.len()));
});
// all scope.spawn'd threads have joined here
```

Cleaner for "fan out a few short-lived workers". The compiler proves the borrows are valid for the scope.

---

## 3. The two type-system marker traits — `Send` and `Sync`

This is where Rust's fearless concurrency story lives.

- **`Send`** — "values of this type can be transferred across thread boundaries" (i.e. *moved* between threads).
- **`Sync`** — "references to values of this type can be shared across threads" (i.e. `&T` is `Send`).

These are auto-implemented by the compiler for any type whose components are `Send`/`Sync`. Most types are both. The interesting cases:

| Type | `Send`? | `Sync`? | Why |
|---|:-:|:-:|---|
| `i32`, `String`, `Vec<T>` (`T: Send`) | ✓ | ✓ | safe |
| `Rc<T>` | ✗ | ✗ | non-atomic counter — races |
| `Arc<T>` (`T: Send + Sync`) | ✓ | ✓ | atomic counter |
| `RefCell<T>` | ✓ | ✗ | runtime borrow check is single-threaded |
| `Mutex<T>` (`T: Send`) | ✓ | ✓ | provides synchronization |
| `*const T`, `*mut T` (raw pointers) | ✗ | ✗ | unchecked aliasing |

The compiler enforces this. `thread::spawn` requires its closure to be `Send + 'static`. If you try to capture an `Rc`, compile error: `Rc cannot be sent between threads safely`. The fix: use `Arc`. **The type system tells you what to use.**

The result: data races are **compile errors**, not runtime bugs.

---

## 4. Channels — message passing between threads

Channels let one thread *send* values to another that *receives*. The standard library provides multi-producer, single-consumer (mpsc) channels:

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel::<i32>();

thread::spawn(move || {
    for i in 0..5 {
        tx.send(i).unwrap();
    }
    // tx dropped here — closes the channel
});

while let Ok(v) = rx.recv() {
    println!("got {}", v);
}
// loop exits when the channel closes (all senders dropped)
```

- `tx.send(v)` — sends, blocks if the channel is bounded and full. Returns `Err` if all receivers are gone.
- `rx.recv()` — blocks until a value arrives. Returns `Err` if all senders are gone.
- `rx.try_recv()` — non-blocking; `Err` if empty.

Multiple senders: clone `tx`. Each clone is its own sender; the receiver drains all of them.

`mpsc::sync_channel(capacity)` is a bounded variant — `send` blocks if the buffer is full, providing back-pressure.

For more sophisticated channels (multiple consumers, broadcast, etc.), the **`crossbeam`** and **`flume`** crates are the standards.

---

## 5. `Mutex<T>` — shared mutable state

When channels don't fit (e.g. you genuinely need a shared mutable counter or a shared cache), use `Mutex`. We saw the basics in Module 16; here's the threaded view:

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        let mut n = c.lock().unwrap();      // acquires lock; held until guard drops
        *n += 1;
    }));
}

for h in handles { h.join().unwrap(); }
println!("counter = {}", *counter.lock().unwrap());     // 10
```

Key points:
- `lock()` returns `Result<MutexGuard<T>, _>`. The `Err` arises only if the lock is **poisoned** (a panicked thread held it). Most code unwraps; sophisticated code recovers.
- The `MutexGuard<T>` derefs to `T`. While it's alive, this thread holds the lock. Drop it as soon as possible — keep critical sections short.
- **Don't hold a lock across `await`** in async code (Module 19) — use the async-aware `tokio::sync::Mutex`.

### 5.1 `RwLock<T>`

```rust
use std::sync::{Arc, RwLock};

let cache = Arc::new(RwLock::new(HashMap::new()));

let r = cache.read().unwrap();             // many readers concurrently
println!("{}", r.len());

let mut w = cache.write().unwrap();         // exclusive
w.insert("k", 1);
```

Read-heavy patterns benefit. Write-heavy: stick with `Mutex`.

---

## 6. Atomics — lock-free primitives

For single-variable updates, atomics are faster than `Mutex`:

```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;

let counter = Arc::new(AtomicU64::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        for _ in 0..1000 {
            c.fetch_add(1, Ordering::Relaxed);
        }
    }));
}

for h in handles { h.join().unwrap(); }
println!("{}", counter.load(Ordering::Relaxed));    // 10000
```

`Atomic*` types: `AtomicBool`, `AtomicU8/16/32/64/usize`, `AtomicI*`, `AtomicPtr`. Operations: `load`, `store`, `fetch_add`, `fetch_sub`, `compare_exchange`, etc.

### 6.1 `Ordering`

The `Ordering` argument controls memory-ordering semantics:
- `Relaxed` — no ordering guarantees beyond atomicity. Fastest. Right for plain counters.
- `Acquire` (load) / `Release` (store) — pair to set up happens-before relationships across threads. Right for "publish a value other threads will see".
- `SeqCst` — sequentially consistent, the strongest. Slowest. The "if in doubt" choice.

For most code: `Relaxed` for counters, `Acquire`/`Release` for flag-style coordination, `SeqCst` if you're not sure. This is the same model as C++'s `std::memory_order_*`. Get it wrong and you have subtle bugs.

For shared-state read-modify-write that's not just a counter, prefer `Mutex` — atomics for one-variable cases.

---

## 7. The `parking_lot` crate

`std::sync::Mutex` is correct but heavyweight on Linux (uses futex; OK) and slower on macOS/Windows (uses pthread mutex). The `parking_lot` crate provides a faster, smaller, poison-free `Mutex`/`RwLock`. Drop-in replacement:

```rust
use parking_lot::Mutex;

let m = Mutex::new(0);
{
    let mut g = m.lock();      // not Result — never returns Err
    *g += 1;
}
```

Most production Rust uses `parking_lot`. Standard library compatibility forced std's `Mutex` to keep its lock-poisoning model; `parking_lot` skips it.

---

## 8. Avoiding deadlock

Two threads, each holding one lock, waiting on the other → deadlock. Same in Rust as in any language. The compiler doesn't help here.

Best practices:
- **Acquire locks in a consistent global order.** If you always lock A before B, no deadlock.
- **Keep critical sections small.** Less time held → less chance of overlap.
- **Don't hold one lock and do unbounded work** (network calls, file I/O, etc.).
- **Avoid nested locking** when you can — restructure into independent operations.

### 8.1 `try_lock`

`mutex.try_lock()` returns `Result` immediately — `Err` if locked. Useful when you can do something else if the lock is unavailable.

---

## 9. Thread-local storage

Sometimes you want per-thread state without sharing. `thread_local!` is the macro:

```rust
use std::cell::RefCell;

thread_local! {
    static COUNTER: RefCell<u32> = RefCell::new(0);
}

COUNTER.with(|c| *c.borrow_mut() += 1);
COUNTER.with(|c| println!("{}", c.borrow()));
```

Per-thread, lazily initialized. Useful for caches, RNGs, format buffers — anything that's expensive to allocate but cheap to keep around per thread.

---

## 10. The pattern — combining channels and shared state

Real concurrent programs usually mix:
- **Channels** for communication and pipeline structure.
- **Shared state** (`Arc<Mutex<T>>` or atomics) for state that genuinely is shared.

Example: a worker pool with a shared result aggregator:

```rust
use std::sync::{Arc, Mutex, mpsc};
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();
    let totals: Arc<Mutex<Vec<u64>>> = Arc::new(Mutex::new(Vec::new()));

    // 4 workers
    let mut workers = Vec::new();
    for id in 0..4 {
        let rx = rx.clone();           // ERROR: rx is single-consumer
        // (we'd need a different channel for multi-consumer; below is a sketch)
    }

    // ... not a full implementation; pattern only ...
}
```

`std::mpsc` is single-consumer. For multi-consumer pools, the canonical answer is the **`crossbeam-channel`** crate or **`flume`** — both provide MPMC channels with the same shape as `mpsc`.

---

## 11. A worked example — fan-out, fan-in

10 worker threads each compute squares, send results back to main:

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel::<u64>();

    for i in 1..=10u64 {
        let tx = tx.clone();
        thread::spawn(move || {
            tx.send(i * i).unwrap();
        });
    }
    drop(tx);                          // drop the original — channel closes when last sender drops

    let mut squares: Vec<u64> = rx.iter().collect();
    squares.sort();
    println!("{:?}", squares);
}
```

Key idiom: clone the sender per worker; drop the original to make sure the channel closes when all workers finish. `rx.iter()` blocks-and-collects until the channel closes.

---

## 12. When to use threads vs async

- **Threads** — small number, mostly CPU-bound work, blocking I/O is fine. Easier to reason about; full OS isolation per task. Memory cost: ~1 MB stack each.
- **Async** (Module 19) — many concurrent tasks, mostly I/O-bound. Cheap per-task (KB-scale), but more complex (futures, executors, pinning).

For a few dozen workers running CPU-bound jobs: threads. For 10 000 simultaneous network connections: async. Many programs use both.

---

## 13. Try this

1. Spawn 8 threads each summing a slice of `Vec<u64>`. Combine results in main. Use `thread::scope` to avoid `Arc`.
2. Build a worker pool: 4 worker threads share a `Receiver`. Use `crossbeam-channel` or wrap `mpsc::Receiver` in `Arc<Mutex<...>>` (less efficient).
3. Why does this fail to compile? Fix it.
   ```rust
   let v = std::rc::Rc::new(vec![1, 2, 3]);
   std::thread::spawn(move || println!("{:?}", v));
   ```
4. Time `Mutex<u64>` increment vs `AtomicU64::fetch_add` under 8-thread contention. Report the ratio.

---

**Next:** [Module 19 — Async, futures, Tokio](./19-async-tokio.md)
