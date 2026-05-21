# Module 16 — Smart Pointers and Interior Mutability

> Goal: master the `Box`/`Rc`/`Arc`/`RefCell`/`Mutex` family. These types let you express ownership and mutation patterns that the borrow checker alone can't — heap allocation, shared ownership, and "mutability through a `&` reference" — while staying memory-safe.

---

## 1. What "smart pointer" means

A smart pointer is a struct that *owns* a value (often on the heap) and dereferences to it via the `Deref` trait. When the smart pointer is dropped, its destructor cleans up.

Rust's central smart pointers, in order of complexity:

| Type | What | When |
|---|---|---|
| `Box<T>` | single owned heap allocation | "I want this on the heap" |
| `Rc<T>` | shared ownership, single-threaded reference count | many owners, one thread |
| `Arc<T>` | shared ownership, atomic reference count | many owners, multi-thread |
| `Cell<T>` | interior mutability, `Copy` types only | mutate through `&Cell` |
| `RefCell<T>` | interior mutability with runtime borrow checking | mutate through `&RefCell`, single-threaded |
| `Mutex<T>` | interior mutability with thread-safe locking | shared mutable state across threads |
| `RwLock<T>` | many readers OR one writer | read-heavy shared state |
| `Cow<T>` | borrow OR own, decided at runtime | might need to allocate |

You'll meet all of these in real code.

---

## 2. `Box<T>` — heap allocation

`Box<T>` is the simplest smart pointer: a unique pointer to a heap-allocated `T`.

```rust
let b: Box<i32> = Box::new(5);
println!("{}", *b);                     // deref
let n: i32 = *b;                         // move out (since i32 is Copy)
```

When `b` is dropped, the heap allocation is freed.

### 2.1 When you need `Box`

Three main cases:

**(1) Recursive types.** A struct/enum that contains itself needs indirection — otherwise its size would be infinite:

```rust
enum List<T> {
    Cons(T, Box<List<T>>),
    Nil,
}
```

`Box<List<T>>` has a fixed size (a pointer). Without the `Box`, the compiler can't compute the size and rejects the type.

**(2) Trait objects.** `dyn Trait` is unsized; you can only hold it behind a pointer. `Box<dyn Trait>` is the owning form:

```rust
let g: Box<dyn Greet> = Box::new(Friendly { ... });
let zoo: Vec<Box<dyn Animal>> = vec![Box::new(Dog), Box::new(Cat)];
```

**(3) Large stack objects.** If a struct is big and you'd rather not move it around (every move copies the bytes), put it on the heap with `Box`. The pointer is the same size regardless of payload.

### 2.2 Box is single owner

Move semantics apply: `let b2 = b1;` invalidates `b1`. There's only one owner. To share, use `Rc` or `Arc`.

---

## 3. `Rc<T>` — shared ownership, single-threaded

`Rc` ("Reference Counted") wraps a value with a counter. Cloning the `Rc` increments the counter; dropping decrements; when the counter hits zero, the value is freed.

```rust
use std::rc::Rc;

let a = Rc::new(String::from("hello"));
let b = Rc::clone(&a);                  // increments count — both own
let c = a.clone();                      // same as Rc::clone

println!("count = {}", Rc::strong_count(&a));    // 3

drop(b);
println!("count = {}", Rc::strong_count(&a));    // 2
```

`Rc::clone` is **cheap** — just a counter bump, no allocation. The convention is to use `Rc::clone(&rc)` rather than `rc.clone()` to make the intent obvious (compare to a deep `Vec.clone()` which would be expensive).

`Rc<T>` is **immutable** through the `Rc`. To mutate the inner value, combine with `RefCell` (next).

`Rc` is **not thread-safe** — incrementing the count is not atomic. Use `Arc` across threads. The compiler will refuse to send an `Rc` between threads (it's not `Send`).

### 3.1 `Weak` references — break cycles

`Rc` cycles leak: two `Rc`s pointing at each other never reach zero. `Rc::downgrade(&rc)` produces a `Weak<T>` — a non-counted reference. Promote with `weak.upgrade()` (returns `Option<Rc<T>>` — `None` if the value was already dropped).

```rust
use std::rc::{Rc, Weak};
let strong: Rc<i32> = Rc::new(5);
let weak: Weak<i32> = Rc::downgrade(&strong);
if let Some(s) = weak.upgrade() {
    println!("{}", s);
}
```

Used to model parent-pointers in trees, observer registries, etc. Without `Weak`, a parent `Rc<Child>` and child `Rc<Parent>` cycle would leak.

---

## 4. `Arc<T>` — shared ownership across threads

`Arc` ("Atomically Reference Counted") is `Rc`'s thread-safe cousin. Same API; cloning uses an atomic counter.

```rust
use std::sync::Arc;
use std::thread;

let data = Arc::new(vec![1, 2, 3]);
let mut handles = vec![];

for _ in 0..4 {
    let d = Arc::clone(&data);
    handles.push(thread::spawn(move || {
        println!("{:?}", d);
    }));
}

for h in handles { h.join().unwrap(); }
```

The `move` closure captures `d`; each thread has its own `Arc`, sharing the underlying `Vec<i32>`. The counter is atomic so the increments don't race.

Atomic ops are slightly more expensive than non-atomic, so use `Rc` when single-threaded. `Arc<T>` requires `T: Send + Sync` to be sent between threads (Module 18).

Like `Rc`, `Arc` is immutable through itself. For shared *mutable* state, use `Arc<Mutex<T>>` or `Arc<RwLock<T>>`.

---

## 5. The `Deref` trait — auto-deref

`Box<T>`, `Rc<T>`, `Arc<T>` all implement `Deref<Target = T>` so they behave like `&T` in most contexts:

```rust
let s = Box::new(String::from("hi"));
println!("{}", s.len());                 // call String::len through Box
let r: &String = &s;                      // coerce Box<String> to &String
let r: &str = &s;                          // double-deref Box -> String -> str
```

Method calls auto-deref. Pattern matching auto-derefs for known smart pointers. Most of the time you don't think about it.

---

## 6. Interior mutability — `Cell` and `RefCell`

The borrow checker enforces "no `&T` and `&mut T` together". Sometimes you need to *mutate through a `&T`* — for caches, observer-pattern callbacks, and graphs. Interior mutability is the escape hatch.

The trick: the inner value is wrapped in a type whose `&self` API allows mutation, with rules enforced *at runtime* instead of at compile time.

### 6.1 `Cell<T>` — for `Copy` types

`Cell` lets you `set()` and `get()` through `&Cell<T>`:

```rust
use std::cell::Cell;

let c = Cell::new(5);
c.set(10);
println!("{}", c.get());     // 10 — even though we only had &c
```

`Cell` requires `T: Copy` (or `Default`). Each `get` returns a copy. Cheap, no runtime checks.

### 6.2 `RefCell<T>` — runtime-checked borrows

`RefCell` allows borrowing through `&RefCell<T>`:

```rust
use std::cell::RefCell;

let r = RefCell::new(vec![1, 2, 3]);
r.borrow_mut().push(4);                 // mutable borrow at runtime
let view = r.borrow();                  // immutable borrow
println!("{:?}", *view);                // [1, 2, 3, 4]
```

`borrow()` returns `Ref<T>` (deref to `&T`); `borrow_mut()` returns `RefMut<T>` (deref to `&mut T`). The same aliasing rule applies — multiple `Ref`s OR one `RefMut` — but enforced at runtime. Violating it **panics**:

```rust
let r = RefCell::new(5);
let _a = r.borrow();
let _b = r.borrow_mut();    // PANIC at runtime — already borrowed
```

`try_borrow()` / `try_borrow_mut()` return `Result` if you want to handle the conflict gracefully.

### 6.3 The `Rc<RefCell<T>>` pattern

The classic way to express "shared, mutable, single-threaded":

```rust
use std::cell::RefCell;
use std::rc::Rc;

let shared = Rc::new(RefCell::new(0));
let a = Rc::clone(&shared);
let b = Rc::clone(&shared);

*a.borrow_mut() += 1;
*b.borrow_mut() += 10;
println!("{}", shared.borrow());   // 11
```

Used in tree / graph structures, observer patterns, and anywhere the lifetime structure is genuinely too dynamic to express purely with the borrow checker.

---

## 7. `Mutex<T>` and `RwLock<T>` — thread-safe interior mutability

The thread-safe equivalents.

### 7.1 `Mutex<T>`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        let mut n = c.lock().unwrap();    // returns MutexGuard, locks until dropped
        *n += 1;
    }));
}

for h in handles { h.join().unwrap(); }
println!("{}", *counter.lock().unwrap());     // 10
```

`mutex.lock()` returns `Result<MutexGuard<T>, _>`. The guard derefs to `T`. Lock is held until the guard drops (end of scope).

The `Result` is for **lock poisoning**: if a thread panics while holding the lock, the lock is "poisoned" and subsequent `lock()` calls return `Err`. You can recover with `.unwrap_or_else(|e| e.into_inner())` if you trust the state.

### 7.2 `RwLock<T>`

```rust
let data = Arc::new(RwLock::new(HashMap::new()));

// many readers concurrently
let r = data.read().unwrap();
println!("{}", r.len());

// exclusive writer
let mut w = data.write().unwrap();
w.insert("k".to_string(), 1);
```

`read()` allows multiple concurrent readers; `write()` is exclusive. Pattern: read-heavy shared state.

### 7.3 The pattern: `Arc<Mutex<T>>` / `Arc<RwLock<T>>`

For shared mutable state across threads, this is the standard combo. `Arc` for shared ownership, `Mutex` / `RwLock` for safe mutation.

For high-performance lock-free counters, use `AtomicU64` etc. (Module 18). For maps, the `dashmap` crate provides a sharded concurrent hash map if `Arc<RwLock<HashMap>>` is too coarse.

---

## 8. `Cow<T>` — borrow or own, on demand

`Cow<'a, T>` ("clone on write") holds either a `Borrowed(&T)` or `Owned(T)`:

```rust
use std::borrow::Cow;

fn fix<'a>(s: &'a str) -> Cow<'a, str> {
    if s.contains('@') {
        Cow::Borrowed(s)                                  // no allocation
    } else {
        Cow::Owned(format!("{}@example.com", s))           // allocates
    }
}

let a = fix("user@example.com");                          // borrowed
let b = fix("user");                                       // owned
println!("{} {}", a, b);
```

`Cow` derefs to the inner `T`, so callers can use it without caring whether it was allocated. Useful in APIs that *might* need to allocate but usually don't.

---

## 9. `Pin<T>` — keep me where you put me

`Pin<P>` is a wrapper that promises a value won't move in memory after being pinned. Mostly relevant to **async** (Module 19) and self-referential structs. You won't write `Pin` directly in application code often; recognize it when you see it in async signatures.

---

## 10. Choosing a smart pointer

A decision tree:

- Need to put a value on the heap, single owner: `Box<T>`.
- Multiple owners, single-threaded: `Rc<T>`.
- Multiple owners, multi-threaded: `Arc<T>`.
- Mutate through a `&T`, single-threaded, `T: Copy`: `Cell<T>`.
- Mutate through a `&T`, single-threaded, any `T`: `RefCell<T>`.
- Mutate from multiple threads, exclusive access: `Mutex<T>` (often `Arc<Mutex<T>>`).
- Many readers, occasional writer, multi-threaded: `RwLock<T>` (often `Arc<RwLock<T>>`).
- Borrow vs own decided at runtime: `Cow<T>`.

If you find yourself wanting "Java-like reference everywhere", that's usually a sign to step back: prefer borrowing where lifetimes allow; reach for `Rc`/`Arc` when the lifetime structure is genuinely dynamic.

---

## 11. Worked example — observable counter

```rust
use std::cell::RefCell;
use std::rc::Rc;

trait Listener {
    fn on_change(&self, value: i32);
}

struct Counter {
    value: i32,
    listeners: Vec<Rc<dyn Listener>>,
}

impl Counter {
    fn new() -> Self { Counter { value: 0, listeners: vec![] } }
    fn subscribe(&mut self, l: Rc<dyn Listener>) { self.listeners.push(l); }
    fn inc(&mut self) {
        self.value += 1;
        for l in &self.listeners {
            l.on_change(self.value);
        }
    }
}

struct Logger { last: RefCell<i32> }

impl Listener for Logger {
    fn on_change(&self, value: i32) {
        let mut last = self.last.borrow_mut();
        println!("changed from {} to {}", *last, value);
        *last = value;
    }
}

fn main() {
    let logger = Rc::new(Logger { last: RefCell::new(0) });
    let mut c = Counter::new();
    c.subscribe(logger.clone());
    c.inc();
    c.inc();
    c.inc();
}
```

`Rc<dyn Listener>` lets multiple owners share each listener; `RefCell<i32>` lets `Logger` mutate `last` through `&self`.

---

## 12. Try this

1. Build a recursive `enum BinaryTree<T> { Leaf, Node(T, Box<...>, Box<...>) }`. Implement `fn count_nodes`.
2. Build an `Rc<RefCell<Node>>` linked list. What goes wrong if you forget to use `Weak` for backward links?
3. Wrap a `HashMap<String, i32>` in `Arc<Mutex<...>>` and have 4 threads each insert 100 entries. Why does the order matter for correctness? What if two threads both did `let v = m.get(); m.insert(k, v + 1);`?
4. Convert this to interior mutability:
   ```rust
   struct Cache { value: Option<String> }
   impl Cache {
       fn get(&mut self) -> &str {
           if self.value.is_none() { self.value = Some(load()); }
           self.value.as_deref().unwrap()
       }
   }
   ```
   Use `RefCell<Option<String>>` so `get` can take `&self` instead of `&mut self`.

---

**Next:** [Module 17 — File I/O](./17-file-io.md)
