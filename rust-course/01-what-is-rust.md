# Module 01 — What Rust Is, and Your First Program

> Goal: by the end of this module you understand *what* Rust is, what's distinctive about it, what the toolchain pieces are (`rustup`, `cargo`, `rustc`), and you have written and run your first program.

---

## 1. What Rust actually is

Rust is a **systems programming language** designed at Mozilla starting in 2010, version 1.0 in 2015, now stewarded by the Rust Foundation. It's used in:
- Operating systems (parts of Linux, Windows, Android).
- Browsers (parts of Firefox; Servo).
- Databases (TiKV, SurrealDB, parts of CockroachDB).
- Web infrastructure (Cloudflare, Discord, Dropbox).
- Embedded firmware, command-line tools, game engines, blockchain runtimes.

It overlaps with C and C++ on capability — direct memory control, no garbage collector, native binary output — and pulls features from functional / ML-family languages: algebraic data types, pattern matching, traits, type inference.

Three things make Rust distinctive, and they show up in every example you'll write:

1. **Ownership.** Each value has exactly one *owner* (a variable). When the owner goes out of scope, the value is freed — no GC. The compiler tracks this statically. Module 05.
2. **Borrowing.** Instead of copying values everywhere, code passes around *references* (`&T`, `&mut T`). The compiler enforces aliasing rules: you can have many immutable borrows OR one mutable borrow, never both. This eliminates data races at compile time. Module 06.
3. **Zero-cost abstractions.** High-level constructs (iterators, generics, async) compile down to code that's roughly as fast as if you'd hand-written the C version. Generics monomorphize; iterators inline; there's no runtime to pay.

Rust trades a *steeper* learning curve (you fight the borrow checker) for guarantees you can't get from C++:
- No null pointer dereferences (no null at all — use `Option`).
- No data races between threads (compile error, not runtime crash).
- No use-after-free, no double-free, no buffer overflow (in safe code).
- Pattern-matching exhaustiveness checks.

---

## 2. The toolchain: `rustup`, `cargo`, `rustc`

Three pieces you'll use constantly:

- **`rustup`** — the toolchain manager. Installs and switches between Rust versions (`stable`, `beta`, `nightly`), targets (cross-compile to ARM, WASM, etc.), components (`rust-analyzer`, `clippy`, `rustfmt`).
  ```
  rustup update                       # upgrade your installed toolchains
  rustup install nightly
  rustup target add wasm32-unknown-unknown
  rustup component add clippy rustfmt
  ```

- **`cargo`** — the build system + package manager + test runner. The face of Rust dev. You'll rarely call `rustc` directly.
  ```
  cargo new myapp                     # scaffold a project
  cargo build                         # compile (debug)
  cargo build --release               # optimized
  cargo run                           # build and execute
  cargo test                          # run unit tests
  cargo check                         # type-check without producing a binary (fast)
  cargo clippy                        # lint
  cargo fmt                           # auto-format
  ```

- **`rustc`** — the compiler itself. `cargo` invokes it under the hood. You'll see `rustc` directly only for one-file experiments or debugging build issues.

There's only one official compiler (`rustc`). It's based on **LLVM** for its optimizer/codegen backend.

### 2.1 Verifying the install

```
$ rustc --version
rustc 1.83.0 (90b35a623 2024-11-26)

$ cargo --version
cargo 1.83.0 (5ffbef321 2024-10-29)
```

If you see those, you're good. Module 22 covers the build tooling in depth.

---

## 3. Your first program — the no-Cargo way

Make a file `hello.rs`:

```rust
fn main() {
    println!("Hello, world");
}
```

Compile and run:
```
$ rustc hello.rs
$ ./hello
Hello, world
```

`rustc` produced a native executable in the current directory. No JVM, no interpreter — `./hello` is a stand-alone binary.

Word by word:
- `fn main()` — declares a function named `main` taking no arguments. The program starts here.
- `println!` — a **macro** (note the `!`). Macros expand at compile time. `println!` formats and writes to stdout.
- `"Hello, world"` — a string literal of type `&'static str`. We'll explain that signature in Module 08.
- `;` — terminates a statement. Like Java/C++.

That's it. One macro call.

---

## 4. Your first program — the Cargo way (preferred)

Real Rust development always uses `cargo`. Scaffold a project:

```
$ cargo new hello
     Created binary (application) `hello` package

$ cd hello
$ ls
Cargo.toml  src/

$ tree
hello/
├── Cargo.toml
└── src/
    └── main.rs
```

`Cargo.toml`:
```toml
[package]
name = "hello"
version = "0.1.0"
edition = "2021"

[dependencies]
```

`src/main.rs` (cargo wrote this):
```rust
fn main() {
    println!("Hello, world!");
}
```

Run it:
```
$ cargo run
   Compiling hello v0.1.0 (...)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Hello, world!
```

Cargo:
1. Read `Cargo.toml`.
2. Compiled `src/main.rs` to `target/debug/hello`.
3. Ran the binary.

`cargo build --release` puts an optimized binary at `target/release/hello`.

---

## 5. Anatomy of a Cargo project

```
hello/
├── Cargo.toml          ← package manifest (deps, metadata, build settings)
├── Cargo.lock          ← exact versions resolved (auto-generated; commit it for binaries)
├── src/
│   ├── main.rs         ← binary crate root (because of [[bin]] / default convention)
│   └── lib.rs          ← library crate root (if a library)
├── tests/              ← integration tests
├── examples/           ← example binaries
├── benches/            ← benchmarks
└── target/             ← build output (don't commit; in .gitignore)
```

A package can have one library (`src/lib.rs`) and any number of binaries (`src/main.rs`, `src/bin/foo.rs`, etc.). Module 10 covers the layout.

---

## 6. What makes Rust *feel* different (preview)

A small comparison. Here's a function that adds two numbers in three languages:

Java:
```java
int add(int a, int b) { return a + b; }
```

C:
```c
int add(int a, int b) { return a + b; }
```

Rust:
```rust
fn add(a: i32, b: i32) -> i32 {
    a + b              // no semicolon — this is an expression returning the result
}
```

Differences worth knowing now:
- Type annotations come *after* the name (`a: i32`), as in many ML-family languages.
- The return type is after `->`.
- The last *expression* in a function body is the return value (no `return` keyword needed).
- A statement ending with `;` is **not** an expression that produces a value.

The expression-vs-statement distinction is one of the first things to internalize. Module 04 returns to it.

---

## 7. Comments and docs

```rust
// single-line comment

/* multi-line
   comment */

/// Doc comment, attached to the *next* item. Markdown-formatted.
/// Used by `cargo doc` to generate HTML.
fn add(a: i32, b: i32) -> i32 { a + b }

//! Inner doc comment, attached to the *enclosing* module/crate.
//! Used at the top of `lib.rs`.
```

`cargo doc --open` builds and shows the docs for your crate plus all dependencies — beautifully cross-linked. It's one of Rust's quiet superpowers.

---

## 8. The mental model: source → executable

```
   src/main.rs  ──cargo build──▶  rustc  ──LLVM──▶  target/debug/hello
   (text)                          │                  (native binary)
                                   └──borrow checker etc.──── compile-time only
```

Rust compiles ahead-of-time to a native binary. There is no virtual machine, no JIT, no garbage collector. The runtime is essentially:
- a thin layer that handles `panic!`, the heap allocator, and stack unwinding,
- whatever you bring in via dependencies.

A "Hello, world" Rust binary is a few hundred KB; with `--release` and stripped, it's smaller. The output runs on the target system without needing a Rust install.

We'll walk through this pipeline in detail in Module 02.

---

## 9. A small extension

Read a command-line argument; greet by name.

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    let name = if args.len() > 1 { &args[1] } else { "world" };
    println!("Hello, {}!", name);
}
```

Run:
```
$ cargo run
Hello, world!
$ cargo run -- Alice
Hello, Alice!
```

The `--` separates `cargo`'s args from the program's args.

Things this introduces:
- `use std::env;` — pulls a path into scope. Like Java's `import`.
- `let` declares a local. By default **immutable** — you can't reassign `args` after this.
- `Vec<String>` — a heap-allocated, growable vector of `String` values. Module 13.
- `env::args()` — iterator over the program's CLI args, including `argv[0]`.
- `.collect()` — turns an iterator into a collection (here, a `Vec<String>`). Module 15.
- `if ... { ... } else { ... }` — like other languages, but here used as an *expression* whose value is assigned to `name`.
- `&args[1]` — a *reference* to the second element. Module 06.
- `println!` with `{}` — a format placeholder.

---

## 10. Try this

1. Scaffold a project, run it, edit `main.rs` to print your name. Run again.
2. Replace `Vec<String>` with `Vec<_>` and let the compiler infer. Verify it still compiles.
3. What happens when you write `let x = 5; x = 6;`? Read the compile error.
4. What happens when you remove `use std::env;` but still call `env::args()`? Read the error and fix it.

---

**Next:** [Module 02 — How Rust compiles and runs](./02-compilation-and-runtime.md)
