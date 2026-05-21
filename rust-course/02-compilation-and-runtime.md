# Module 02 — How Rust Compiles and Runs

> Goal: walk the entire pipeline from `.rs` source to a running binary. Understand what `rustc` does, what the borrow checker is, what the runtime model is (vs. Java's JVM), where memory comes from, and what "no garbage collector" actually means in practice. This mental model underpins every later module.

---

## 1. The full pipeline at a glance

```
   src/main.rs
   src/lib.rs
   external crates                   crate dependency graph
        │
        ▼
  ┌──────────────┐
  │   rustc      │   (one crate at a time; cargo orchestrates)
  ├──────────────┤
  │ 1. Lex/Parse │   tokens → AST
  │ 2. Resolve   │   names, imports
  │ 3. Type check│   inference + checks
  │ 4. Borrow    │   ownership/lifetime analysis  ← Rust-specific
  │ 5. MIR build │   "Mid-level IR" — Rust's own optimization layer
  │ 6. LLVM IR   │   lowered, handed to LLVM
  │ 7. LLVM opt  │   inline, vectorize, dead-code, etc.
  │ 8. Codegen   │   produce object files
  │ 9. Link      │   produce executable / shared library
  └──────┬───────┘
         ▼
   target/debug/myapp
   target/release/myapp     ← native binary, no runtime VM
```

Cargo runs this for each crate (your code + every dependency). Crates are compiled in dependency order, in parallel where possible, and cached.

---

## 2. What `rustc` does that Java's `javac` doesn't

`javac` produces JVM bytecode. The JIT compiles to native at runtime. The runtime has a GC.

`rustc` produces a **native binary directly**. There is no bytecode, no JVM, no JIT, no GC. The output runs on the OS like a C program does.

But Rust adds two things `javac` can't do:

### 2.1 Borrow-check phase

After type-check, before code-gen, the **borrow checker** verifies ownership and lifetime rules:
- Every value has exactly one owner.
- References (`&T`, `&mut T`) don't outlive their referent.
- You can have many `&T` simultaneously, **OR** one `&mut T`, never both.

If your code violates these rules, the compiler refuses. This eliminates entire classes of bugs (use-after-free, data races, iterator invalidation) at compile time.

The borrow checker is the source of most "I don't understand the compiler" frustration when learning Rust. After Modules 05–07 you'll be fluent in it.

### 2.2 Monomorphization

When you write a generic function:
```rust
fn max<T: Ord>(a: T, b: T) -> T { if a > b { a } else { b } }
```

`rustc` generates a separate specialized copy for *each concrete type* used: one for `i32`, one for `String`, etc. This is **monomorphization**. The result is fast (no virtual dispatch, fully inlinable) and compiled binary size grows with usage.

Java erases generics — `List<String>` and `List<Integer>` share one bytecode + casts. Rust does the opposite. Module 11.

---

## 3. The runtime model

A running Rust program has:

```
process memory
├── Stack (one per thread)        ← function frames, locals
├── Heap                           ← Box, Vec, String, etc.
└── Static / read-only             ← string literals, const data
```

That's the entire runtime data model. Compare to a JVM, which adds a heap GC, metaspace, code cache, JIT compilation threads, etc. Rust has none of those.

### 3.1 Stack

Each thread gets a stack. Function calls push frames; returns pop. Locals live in their frame. **Sized** values (you know their size at compile time) can live on the stack.

Stack size defaults to ~8 MB on Linux/macOS for the main thread, ~2 MB for spawned threads. Configurable via `Builder::stack_size`. Stack overflow aborts the process (no `StackOverflowError`).

### 3.2 Heap

Anything **dynamically sized** or that needs to outlive its creating frame goes on the heap. You opt in:
- `Box<T>` — single owned heap allocation.
- `Vec<T>` — growable array on the heap.
- `String` — growable UTF-8 string on the heap.
- `Rc<T>` / `Arc<T>` — shared ownership via reference counting (Module 16).

The default global allocator is the system's `malloc`/`free`. You can swap allocators (mimalloc, jemalloc) per-binary if you want.

### 3.3 No GC, but also no manual `free`

You never write `free`. When the *owner* goes out of scope, the value's destructor (`Drop` impl) runs — releasing memory, closing files, releasing locks, etc. This is the same RAII pattern as C++, statically enforced.

```rust
fn demo() {
    let s = String::from("hello");   // allocates on heap
    // ... use s ...
}                                    // s goes out of scope; allocation freed automatically
```

There's no pause. No GC threads. Memory is freed deterministically at the closing brace.

---

## 4. Crates and the compilation unit

A **crate** is the unit of compilation. Two flavors:
- **Binary crate** — has a `main` function, produces an executable.
- **Library crate** — has no `main`, produces a `.rlib` (Rust library, used by other Rust crates) or `.so`/`.dylib`/`.dll` if requested.

A **package** is a directory with a `Cargo.toml`; it can contain one library crate and any number of binary crates.

```
hello/
├── Cargo.toml
├── src/
│   ├── lib.rs              ← library crate root (optional)
│   ├── main.rs             ← default binary
│   └── bin/
│       └── tool.rs         ← additional binary
```

Importantly: **the crate is the unit of incremental compilation**. Change one file; only that crate (and downstream crates) need to recompile. Big projects split into many small crates so changes compile fast.

---

## 5. Cargo's role

`cargo build` does:
1. Read `Cargo.toml` and `Cargo.lock`.
2. Resolve the dependency graph.
3. Fetch missing crates from `crates.io` (or git, or a registry) into `~/.cargo/registry/`.
4. Compute a build plan (which crates, in what order, with what feature flags).
5. Invoke `rustc` per crate, in parallel where the graph allows.
6. Link the final binary.
7. Cache intermediate `.rlib` and incremental data under `target/`.

Cargo also handles:
- `cargo check` — type-check + borrow-check, but skip codegen (5–10× faster than full build).
- `cargo build --release` — switches to optimized profile (`-O3`, LTO if configured).
- Workspaces — multiple packages building together with shared `Cargo.lock`.
- Features — conditional compilation flags toggled per dependency.

Module 22 deep-dives Cargo (and Bazel for monorepos).

---

## 6. Profiles and configuration

`Cargo.toml` can override compile flags per profile:

```toml
[profile.dev]
opt-level = 0
debug = true                # full debug info
incremental = true

[profile.release]
opt-level = 3
debug = false
lto = "thin"                # link-time optimization
codegen-units = 1           # fewer = better optimization, slower compile
strip = "symbols"
```

`opt-level`:
- 0 — no optimization (debug, default).
- 1, 2, 3 — increasing optimization.
- "s", "z" — optimize for size.

`debug = true` keeps debug info in the binary (so backtraces show line numbers).

`lto` (link-time optimization) does inlining across crate boundaries; "thin" is a good cost/benefit tradeoff.

---

## 7. What's in the binary

A simple `cargo build --release` for `Hello, world` produces a binary that's a few hundred KB on Linux:

```
$ cargo build --release
$ size target/release/hello
   text    data    bss    dec    hex    filename
   ...    ...     ...     ...    ...    target/release/hello
```

Most of that is:
- The standard library (statically linked by default).
- Panic/unwinding machinery.
- Format-string code (it's bigger than you'd expect).

You can shrink with:
- `[profile.release] strip = "symbols"`
- `panic = "abort"` (no unwinding).
- `#![no_std]` (drop the standard library — for embedded; you keep `core` and `alloc`).

Embedded Rust binaries can be a few KB. Web-server binaries are typically a few MB.

---

## 8. Dynamic linking

By default Rust *statically* links the standard library and dependencies. The output is a self-contained binary — no shared library to deploy alongside.

You can dynamically link via `crate-type = ["dylib"]`, but there's no stable Rust ABI between compiler versions; you'd be locked to one toolchain. In practice, dynamic linking is mostly for FFI (calling C libraries), not for sharing Rust code.

---

## 9. The borrow checker, demystified at a high level

You'll meet it constantly. A simplified mental model:

The compiler tracks, for every value:
- Its lifetime — from creation to the last use (this is **not** the same as scope; it's the "non-lexical lifetime" — see Module 06).
- Its current borrowing state — how many `&T` exist, whether a `&mut T` exists.

It rejects programs where:
- A reference outlives its target.
- An `&T` and `&mut T` overlap in lifetime.
- Two `&mut T` overlap.
- A moved-from variable is reused.

The error messages are usually quite good and tell you which line conflicts with which. Treat them as the type-checker telling you about a memory bug.

---

## 10. Runtime panics

If an *unrecoverable* error happens at runtime — index out of bounds, integer division by zero (in debug), unwrap on `None`, an explicit `panic!()` — Rust **panics**. The default behavior:
1. Prints an error message and a backtrace (set `RUST_BACKTRACE=1` for full).
2. Unwinds the stack, running each frame's destructors.
3. Terminates the thread (or the whole process if it's the main thread).

You can configure `panic = "abort"` to skip unwinding and just `abort()`. Smaller binary, no destructors run. Common in embedded.

Panics are *not* exceptions. You generally don't catch them. Recoverable errors use `Result<T, E>` (Module 14).

---

## 11. Editions

Rust ships a new "edition" every ~3 years. An edition is a way to introduce small breaking changes (new keywords, syntax tweaks) without breaking older code:
- 2015 — initial.
- 2018 — `?` operator finalized, `dyn Trait` syntax, simpler module paths.
- 2021 — disjoint closure captures, `IntoIterator` for arrays.
- 2024 — bigger update; new lifetime defaults, async-fn-in-trait stabilization, more.

Each crate declares its edition in `Cargo.toml`:
```toml
edition = "2021"
```

Crates of different editions can interoperate. The compiler handles each crate per its declared edition. New code uses the latest stable edition.

---

## 12. Practical takeaways

- **`cargo check`** is your fastest feedback loop. Use it constantly.
- **`cargo clippy`** catches many idiom and correctness issues `rustc` doesn't. Run it before pushing.
- **`cargo fmt`** normalizes style. Configure your IDE to format on save.
- **`cargo doc --open`** is invaluable when learning a new dependency.
- **`RUST_BACKTRACE=1 cargo run`** to see panic backtraces.
- **`cargo build --timings`** shows where compile time is spent — useful for big projects.

---

## 13. Try this

1. Run `cargo new --lib mylib` and inspect what got generated. Then `cargo new myapp` and make `myapp` depend on `mylib` (edit `Cargo.toml` to add `mylib = { path = "../mylib" }`).
2. Compare `cargo build` vs `cargo build --release` output sizes for `Hello, world`.
3. Add `[profile.release] strip = "symbols"` and rebuild. Note the size shrink.
4. Force a panic (`fn main() { let v: Vec<i32> = vec![1,2,3]; v[100]; }`). Run with and without `RUST_BACKTRACE=1`.
5. Run `cargo doc --open` on a project. Add a doc comment to a function. Rebuild docs and refresh.

---

**Next:** [Module 03 — Variables, primitives, mutability](./03-variables-primitives-mutability.md)
