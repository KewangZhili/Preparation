# Rust: From First Principles to Production

A structured, exhaustive, notes-style course on Rust. Start at Module 01 — every concept is built from scratch, in order. No skipping links. No motivational fluff. Just notes, examples, and the *why* behind each thing.

The endgame: you can write competitive-programming code, read and modify large enterprise Rust codebases (cargo workspaces and Bazel `rules_rust` monorepos), build production web services with Axum, and reason about ownership, lifetimes, and unsafe code well enough to debug a deadlock or undefined-behavior bug.

---

## How to use this course

1. Read modules **in order**. Each builds on the previous.
2. **Type the examples.** Don't paste. Muscle memory matters — especially for the borrow checker.
3. Install Rust: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`. This installs `rustup` (toolchain manager), `cargo` (build/test/run), and `rustc` (compiler).
4. Editor: VS Code with the official `rust-analyzer` extension is the best experience by a wide margin. CLion / RustRover also work.
5. Most examples can be run with `cargo run` from a small project, or via the playground (`https://play.rust-lang.org`) for one-offs.
6. Don't skip Module 05–07 (ownership / borrowing / lifetimes). They are Rust's central novelty; without them every later module fights you.

---

## Course map

### Part I — Foundations: writing your first Rust code

| # | Module |
|---|---|
| 01 | [What Rust is, toolchain, your first program](./01-what-is-rust.md) |
| 02 | [How Rust compiles and runs — the full pipeline](./02-compilation-and-runtime.md) |
| 03 | [Variables, primitives, mutability](./03-variables-primitives-mutability.md) |
| 04 | [Operators, control flow, functions](./04-operators-control-flow-functions.md) |

### Part II — The defining ideas

| # | Module |
|---|---|
| 05 | [Ownership](./05-ownership.md) |
| 06 | [Borrowing and references](./06-borrowing-references.md) |
| 07 | [Lifetimes](./07-lifetimes.md) |

### Part III — Building real types

| # | Module |
|---|---|
| 08 | [Strings and slices](./08-strings-and-slices.md) |
| 09 | [Structs, enums, pattern matching](./09-structs-enums-matching.md) |
| 10 | [Modules, crates, visibility](./10-modules-crates-visibility.md) |
| 11 | [Generics](./11-generics.md) |
| 12 | [Traits](./12-traits.md) |

### Part IV — Standard library and idioms

| # | Module |
|---|---|
| 13 | [Collections](./13-collections.md) |
| 14 | [Error handling: `Result`, `Option`, `?`](./14-error-handling.md) |
| 15 | [Closures and iterators](./15-closures-iterators.md) |
| 16 | [Smart pointers and interior mutability](./16-smart-pointers.md) |
| 17 | [File I/O](./17-file-io.md) |

### Part V — Concurrency

| # | Module |
|---|---|
| 18 | [Threads, `Send`/`Sync`, channels, mutexes](./18-concurrency-basics.md) |
| 19 | [Async, futures, Tokio](./19-async-tokio.md) |
| 19b | [Async deep dive — `Pin`, executor, structured concurrency, cancellation](./19b-async-deep.md) |

### Part VI — Under the hood

| # | Module |
|---|---|
| 20 | [Memory model and `unsafe`](./20-memory-and-unsafe.md) |
| 21 | [Modern Rust (editions 2021/2024)](./21-modern-rust.md) |

### Part VII — Building real systems

| # | Module |
|---|---|
| 22 | [Build tools: Cargo and Bazel `rules_rust`](./22-build-tools.md) |
| 23 | [Testing](./23-testing.md) |
| 24 | [Web services with Axum](./24-axum-web.md) |
| 24b | [Axum deep dive — Tower middleware, custom extractors, WebSockets, gRPC](./24b-axum-deep.md) |
| 25 | [Persistence: SQLx and Diesel](./25-persistence.md) |
| 26 | [Enterprise patterns: tracing, serde, layering](./26-enterprise-patterns.md) |

### Part VIII — Reading other people's Rust

| # | Module |
|---|---|
| 27 | [Reading large Rust codebases (cargo + Bazel)](./27-reading-large-codebases.md) |
| 28 | [Competitive programming in Rust](./28-competitive-programming.md) |

---

## Conventions in this course

- Code blocks are **runnable** unless explicitly marked with `// fragment` or `// pseudo`.
- Compiler errors quoted are simplified for readability.
- Edition assumed: **2021** (the current default; 2024 was stabilized late 2024). Where 2024 differs meaningfully, it's flagged.
- Anything `nightly`-only is flagged.
- "Try this" exercises are at the end of each module. Do them before moving on.

Start at [Module 01 — What Rust is](./01-what-is-rust.md).
