# Module 20 — Memory Model and `unsafe`

> Goal: understand Rust's memory model in detail. What "no garbage collector" really buys you, what `unsafe` actually unlocks (it's narrower than you think), what *undefined behavior* is, and the small set of patterns that make `unsafe` defensible.

This is the module that turns "Rust user" into "Rust developer" the way the JVM module did for Java. You don't need to *write* unsafe code often. You need to *understand* it because it shapes every safe abstraction.

---

## 1. The memory model in one sentence

Rust has stack frames, heap allocations via the global allocator, and read-only static data. There is **no garbage collector**, no JIT, no managed runtime. Memory is freed deterministically when its owner is dropped.

That's it. Nothing else.

```
process memory
├── code segment (.text)         executable instructions
├── read-only data (.rodata)     string literals, const data
├── BSS / static                 static mut variables, zeroed
├── heap                         malloc/free via the global allocator
└── stacks (one per thread)      function frames, locals, register saves
```

A binary built with `cargo build --release` is a regular ELF / Mach-O / PE executable. Tools like `ldd`, `gdb`, `lldb`, `perf`, `valgrind` work on Rust binaries the same as on C binaries.

---

## 2. The stack

Each thread has a stack — typically 8 MB on Linux/macOS for the main thread, 2 MB for spawned threads (configurable via `Builder::stack_size`).

Function calls push frames; returns pop. A frame holds:
- parameters and locals (only `Sized` types — known size at compile time),
- the return address,
- saved registers,
- spill slots for the optimizer.

Stack overflow on Linux/macOS is caught by a guard page → SIGSEGV → the runtime aborts the process. There's no Rust-level recovery (no `StackOverflowError` to catch).

### 2.1 What goes on the stack

Anything `Sized` and not explicitly heap-allocated. So:
- primitives, fixed-size arrays, structs of `Sized` fields,
- the *fat pointers* of `&[T]`, `&str`, `&dyn Trait`, `&mut T`,
- the three-word `Vec` / `String` *headers* (the heap buffer is separate),
- the pointer of a `Box<T>`, `Rc<T>`, `Arc<T>` (the inner value is on the heap).

`Vec<T>` lives partly on the stack (3 words: ptr, len, cap) and partly on the heap (the buffer). Same for `String`, `BTreeMap`, etc.

---

## 3. The heap

Rust's allocator API is the **`GlobalAlloc`** trait, with a default implementation that calls `malloc` / `free` on most platforms. You can swap it (e.g. to `mimalloc`, `jemallocator`) per-binary by setting `#[global_allocator]`:

```rust
use mimalloc::MiMalloc;
#[global_allocator]
static GLOBAL: MiMalloc = MiMalloc;
```

Heap allocations happen when you:
- `Box::new(value)`,
- `Vec::new()` (lazy — first push allocates),
- `String::new()` (same),
- `Rc::new`, `Arc::new`,
- container methods that grow.

Rust does *not* secretly heap-allocate behind your back. Every allocation is visible (sometimes via a method like `to_string` or `to_vec`).

---

## 4. RAII and `Drop`

When a value goes out of scope, its `Drop` impl runs. For owned heap data, this calls the allocator to free. For files / sockets / locks, the OS handle is released. The compiler inserts the calls — **deterministic destruction**.

```rust
{
    let v = vec![1, 2, 3];        // heap allocation
    let f = File::open("x")?;     // OS fd
    // ...
}                                  // f.close() then v.dealloc() — in reverse declaration order
```

Variables drop in **reverse declaration order** (LIFO). Struct fields drop in **declaration order**. Module 05 covered this; the takeaway here is: it's deterministic, no GC pauses.

---

## 5. The static / read-only segment

```rust
static BANNER: &str = "Hello, World";        // in .rodata
static mut COUNTER: u32 = 0;                  // in .bss; unsafe to access
const MAX: u32 = 100;                          // inlined; no memory
```

`'static` lifetime means "lives for the entire program" — values in this segment satisfy it. So do values whose memory the program-wide owner never drops (e.g. leaked `Box::leak(b)`).

---

## 6. What "memory safe" means

Safe Rust prevents:
- **Use-after-free** — the borrow checker won't let a reference outlive its target.
- **Double-free** — only one owner, and `Drop` runs once.
- **Buffer overflow** — array/slice index is bounds-checked at runtime; out-of-range panics.
- **Null pointer deref** — there's no null. Use `Option<T>`.
- **Data races** — `Send`/`Sync` and the borrow checker rule out concurrent unsynchronized access.
- **Iterator invalidation** — borrowing into a collection while mutating it doesn't compile.

What it *doesn't* prevent (these are bugs but not unsoundness):
- Memory leaks (you can `Box::leak`, create cycles with `Rc`, etc.).
- Deadlocks.
- Logic bugs.
- Integer overflow (panics in debug, wraps in release).
- Stack overflow.

---

## 7. `unsafe` — the escape hatch

Some things genuinely need to break the rules: implementing low-level data structures, FFI to C, performance hacks, hardware/MMIO access. Rust provides `unsafe { ... }` blocks, `unsafe fn`, and `unsafe trait`.

`unsafe` lets you do exactly five things you couldn't do in safe Rust:
1. **Dereference raw pointers** (`*const T`, `*mut T`).
2. **Call an `unsafe fn`**.
3. **Access or modify a mutable static variable** (`static mut`).
4. **Implement an `unsafe trait`** (e.g. `Send`, `Sync` manually).
5. **Access fields of a `union`**.

That's the **whole list**. Every other Rust rule still applies inside an `unsafe` block — you still need correct types, the borrow checker still runs on safe references.

```rust
let mut x = 5;
let p1: *const i32 = &x;          // raw const pointer — safe to create
let p2: *mut i32 = &mut x;         // raw mut pointer — safe to create

unsafe {
    println!("{}", *p1);          // unsafe — deref raw pointer
    *p2 = 10;
}
println!("{}", x);                 // 10
```

Creating raw pointers is safe; *dereferencing* them is not. The compiler can't prove they're valid.

### 7.1 What you must uphold inside `unsafe`

Safety in Rust = absence of *undefined behavior* (UB). `unsafe` doesn't suspend safety; it **transfers responsibility for upholding it from the compiler to you**.

You must guarantee:
- pointers are valid (non-null, aligned, point to live memory),
- aliasing rules are still respected (no `&mut` overlap with `&` or another `&mut`),
- types match (transmute is fragile),
- bytes you read as `T` were written as `T`,
- no data races,
- `Send`/`Sync` invariants are real,
- ...and a host of subtler things.

Violating any of these is **undefined behavior** — the compiler is free to do anything (and modern optimizers will).

### 7.2 The `unsafe fn`

A function declared `unsafe fn` says "I have preconditions you must verify; calling me without verifying is UB":
```rust
unsafe fn read_ptr(p: *const i32) -> i32 { *p }

let n = 5;
let p: *const i32 = &n;
let v = unsafe { read_ptr(p) };   // caller asserts p is valid
```

You call `unsafe fn` only inside an `unsafe` block. The keyword acknowledges responsibility.

### 7.3 The `unsafe trait`

Some traits' implementations have invariants the compiler can't verify. `Send` and `Sync` are the famous ones:

```rust
unsafe impl Send for MyType {}
```

You're promising: "values of `MyType` really can be moved between threads safely." A wrong impl is undefined behavior.

### 7.4 `unsafe` does **not** disable type checking

`unsafe` is much narrower than C's "anything goes". You still can't:
- Compile-error your way past type mismatches without explicit casts.
- Bypass the borrow checker on safe references.
- Skip drop.

It's a sharp tool — but limited.

---

## 8. Encapsulating `unsafe`

A typical pattern: a small `unsafe` block buried inside an otherwise safe API. The library author proves the unsafe block's invariants; users use the safe API freely.

For example, `Vec`'s implementation is full of `unsafe` (raw pointers, manual memory management) but the public API is entirely safe.

The art of `unsafe` is to write the smallest possible unsafe block, document the invariants it relies on, and expose only safe interfaces. **Most application code uses zero `unsafe`.** Library code uses small, focused `unsafe` blocks.

---

## 9. FFI — calling C, being called by C

The most common `unsafe` use: interop with C.

```rust
extern "C" {
    fn abs(input: i32) -> i32;       // declare a C function
}

fn main() {
    let x = unsafe { abs(-3) };
    println!("{}", x);                 // 3
}
```

`extern "C"` declares C ABI. The `unsafe` block is required because the compiler can't verify the C function's preconditions (it might segfault, deref bad memory, etc. — Rust can't enforce safety across the FFI boundary).

To export Rust to C:
```rust
#[no_mangle]
pub extern "C" fn add(a: i32, b: i32) -> i32 { a + b }
```

`#[no_mangle]` keeps the symbol name; `extern "C"` selects the ABI.

The `bindgen` crate generates Rust bindings from C headers; `cbindgen` generates C headers from Rust. Both are standard for FFI.

---

## 10. Undefined behavior — what to actually fear

UB in Rust includes:
- Reading uninitialized memory.
- Producing an invalid value (`bool` other than 0 or 1; `&` to a freed value; padding bits in a `T` interpreted as data).
- Aliasing violations (two `&mut`s; a `&` and `&mut` overlap; dropping while borrowed).
- Data races.
- Calling a function with the wrong ABI signature.

Modern optimizers exploit "no UB" assumptions aggressively. A test passing in debug doesn't prove a release build is sound. **Run your `unsafe` code under Miri** (`cargo +nightly miri test`) — an interpreter that catches most UB.

---

## 11. Memory layout — `repr`

By default, Rust doesn't promise field ordering or padding for `#[derive]` structs. For C interop or specific layouts, use `#[repr(...)]`:

```rust
#[repr(C)]
struct CCompatible { a: i32, b: i32 }     // C layout, predictable

#[repr(transparent)]
struct UserId(u64);                        // identical layout to u64; for FFI

#[repr(packed)]
struct Packed { a: u8, b: u32 }            // no padding (be careful — unaligned access on some archs)
```

Most application structs don't need a `repr`. You'll see them in FFI bindings, network protocol parsers, and embedded.

---

## 12. The thinnest unsafe — `*const`/`*mut`

Raw pointers are just integers with type tags. Two flavors:
- `*const T` — points to a `T`, you intend to read.
- `*mut T` — points to a `T`, you intend to write.

Conversion is cheap and infallible:
```rust
let n = 5;
let p: *const i32 = &n;
let n2: i32 = unsafe { *p };

let mut x = 5;
let mp: *mut i32 = &mut x;
unsafe { *mp = 10; }
```

You can `cast`:
```rust
let p: *const i32 = &n;
let p_u8 = p as *const u8;      // cast to a different pointee type
let p_mut = p as *mut i32;       // cast away const (write through it = UB unless lawful)
```

Raw pointers don't have lifetimes or aliasing rules at the type level. Inside `unsafe`, you must respect aliasing yourself.

---

## 13. `MaybeUninit<T>` — avoiding the "uninitialized" footgun

You want to allocate space for a `T` but not yet fill it. The wrong way:
```rust
let x: T = unsafe { std::mem::uninitialized() };  // DEPRECATED — was always UB for non-trivial T
```

The right way:
```rust
use std::mem::MaybeUninit;

let mut x: MaybeUninit<MyStruct> = MaybeUninit::uninit();
// ... write fields via raw pointers ...
let init: MyStruct = unsafe { x.assume_init() };
```

`MaybeUninit<T>` is "T's worth of bytes, possibly uninitialized". You can't read it until `assume_init()`. Used heavily inside `Vec` and other low-level types.

---

## 14. When to reach for `unsafe`

Honest answers:
- **Performance-critical inner loops** where you've measured a real win.
- **Implementing data structures** (linked lists, ring buffers, lock-free queues) where the borrow checker can't express what you need.
- **FFI** to C libraries.
- **Embedded** programming with memory-mapped I/O.
- **Compiler/runtime work** (e.g. async runtime internals).

Rule of thumb: never reach for `unsafe` for "convenience". The right answer to "the borrow checker won't let me" is *almost always* a different design — using `Rc<RefCell<T>>`, indices, channels, or an `Arc<Mutex<T>>`.

---

## 15. Try this

1. Read [Vec's source](https://doc.rust-lang.org/src/alloc/vec/mod.rs.html). Find an `unsafe` block. Read its safety comment. Convince yourself the invariants are upheld.
2. What happens at runtime in this snippet (in release mode)? Don't run it; reason.
   ```rust
   unsafe {
       let p: *const u32 = std::ptr::null();
       println!("{}", *p);
   }
   ```
3. Why is this UB even though it compiles?
   ```rust
   let mut x = 1u32;
   let p1 = &mut x as *mut u32;
   let p2 = &mut x as *mut u32;
   unsafe { *p1 = 2; *p2 = 3; }
   ```
   (Hint: aliasing rule for `&mut`. Even via raw pointers, two simultaneously-active `&mut` is UB if you ever convert back.)
4. Run a small program with `cargo +nightly miri run`. Trigger an out-of-bounds read deliberately and see Miri catch it.

---

**Next:** [Module 21 — Modern Rust](./21-modern-rust.md)
