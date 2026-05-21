# Module 27 — Reading Large Rust Codebases

> Goal: open an unfamiliar Rust monorepo or large workspace and become productive without panic. Same skills as Module 28 of the Java course but adapted for Rust — `Cargo.toml`/`BUILD.bazel`, macros and codegen, the patterns that emerge at scale.

---

## 1. The two shapes you'll encounter

**Cargo workspaces** — a root `Cargo.toml` listing many member crates. Member crates depend on each other by `path`. Run `cargo build` from the root.

**Bazel `rules_rust` monorepos** — `BUILD.bazel` files per directory. Targets like `rust_library`, `rust_binary`, `rust_test`. External crates injected via `crate_universe` from `@crates//:NAME`.

Both shapes can have hundreds of crates. The navigation skills are similar.

---

## 2. Map the territory first

When you open a fresh repo:

1. **Find the root.** Look for `Cargo.toml` (often workspace-style with `[workspace]`) and/or `WORKSPACE.bazel` / `MODULE.bazel`.
2. **List members.** `Cargo.toml` `members = [...]` or scan for `BUILD.bazel`.
3. **Find binary entry points.** Search for `rust_binary` (Bazel) or look at `[[bin]]` and `src/main.rs` (Cargo). Each is one runnable program.
4. **Pick one binary.** Trace `main` → handlers → services → repos. After one full slice you understand the shape.
5. **Read the README.** Build commands, deployment story, important crates.

---

## 3. Common module structure

A "service crate" typically:

```
my-service/
├── Cargo.toml or BUILD.bazel
├── src/
│   ├── main.rs           ← #[tokio::main], wiring
│   ├── lib.rs            ← public API of the library half (if any)
│   ├── config.rs
│   ├── error.rs           ← AppError, IntoResponse
│   ├── state.rs            ← AppState
│   ├── routes.rs           ← Router::build()
│   ├── handlers/
│   ├── services/
│   └── repo/
└── tests/                 ← integration tests
```

A "shared library crate":

```
shared-thing/
├── Cargo.toml or BUILD.bazel
└── src/
    ├── lib.rs            ← pub use re-exports the public API
    ├── implementation.rs
    └── ...
```

Reading order: `lib.rs` first (see what's exported), then dive into the modules it uses.

---

## 4. Recognizing patterns from imports

A file's `use` statements tell you what frameworks it uses:

```rust
use axum::{Router, routing::get};            // → web service handler
use sqlx::PgPool;                             // → uses Postgres
use tokio::sync::Mutex;                       // → async, shared state
use tracing::{info, instrument};              // → structured logging
use serde::{Serialize, Deserialize};          // → JSON / config
use anyhow::Context;                           // → application-style error
use thiserror::Error;                          // → library-style error
```

A glance at the imports forecasts what the code will look like. This is faster than reading every line.

---

## 5. Macros — recognize and don't panic

Rust has three flavors of macros, all of which generate code at compile time:

- **`macro_rules!`** — declarative, pattern-based. Common: `vec!`, `println!`, `format!`, `assert_eq!`.
- **Procedural macros, function-like** — `sqlx::query!(...)`, `regex::regex!(...)`. Look like function calls but with `!`.
- **Procedural macros, derive** — `#[derive(Serialize, Deserialize, Clone)]`.
- **Procedural macros, attribute** — `#[tokio::main]`, `#[tracing::instrument]`, `#[axum_macros::debug_handler]`.

When a macro generates non-obvious code, use **`cargo expand`** (a separate tool):

```
$ cargo install cargo-expand
$ cargo expand
```

Prints the expanded source. Reveals what `#[derive(Deserialize)]` actually produces, what `#[tokio::main]` rewrites your `main` into, etc. Invaluable when something feels magic.

The most common macros:
- `#[derive(Serialize, Deserialize)]` — serde JSON support.
- `#[derive(Debug, Clone, PartialEq)]` — std-derived traits.
- `#[derive(Error)]` — `thiserror` error type.
- `#[tokio::main]` — installs the Tokio runtime around `main`.
- `#[tokio::test]` — same for `#[test]`.
- `#[tracing::instrument]` — spans for a function.
- `#[async_trait]` — async methods on traits (mostly legacy now).
- `sqlx::query!` / `query_as!` — compile-time-checked SQL.

---

## 6. Trait-driven design — what to look for

Real Rust services use traits heavily for testability and pluggability. A typical pattern:

```rust
#[async_trait::async_trait]
pub trait UserRepository: Send + Sync {
    async fn find(&self, id: i64) -> Result<Option<User>, RepoError>;
    async fn create(&self, name: &str, email: &str) -> Result<User, RepoError>;
}

pub struct PostgresUserRepository { pool: PgPool }

#[async_trait::async_trait]
impl UserRepository for PostgresUserRepository { ... }

pub struct InMemoryUserRepository { ... }

#[async_trait::async_trait]
impl UserRepository for InMemoryUserRepository { ... }
```

Service layer takes `Arc<dyn UserRepository>` (or generic `UserRepository`). Tests use the in-memory impl; production wires the Postgres one.

When you see `Arc<dyn SomeTrait>`, look for:
- The trait definition.
- Where impls are constructed (often in a `wire.rs` / `bootstrap.rs` / `main.rs`).
- What the abstraction is hiding (DB? HTTP client? clock?).

---

## 7. Async navigation

Spotting where futures actually run:

- **`#[tokio::main]`** — single global runtime; nearly all spawned tasks execute on it.
- **`tokio::spawn(async { ... })`** — fire-and-forget background task.
- **`tokio::select!`** — race multiple futures.
- **`tokio::join!`** — concurrent waiting.
- **`with_graceful_shutdown`** — cancellation point on SIGTERM.

Trace a request from the listener (`axum::serve` or `tonic::transport::Server`) through middleware (`tower::Layer`) into the handler. The path is shorter than it looks — Axum/Tower compose statically.

---

## 8. Handling errors across a codebase

Two patterns coexist:

- **Library crates** export precise `Error` enums (`thiserror`-derived).
- **Application crates** propagate via `anyhow::Error` with `.context(...)`.

`?` between them works because of `From` conversions. Look for `impl From<XError> for YError` impls — they're the seams.

When debugging an error, read the `anyhow` chain: `Caused by:` lines walk you from the symptom to the root.

---

## 9. Tests as documentation

Test files are excellent docs. They show:
- What inputs are valid.
- What outputs are expected.
- Edge cases the team cared about.

Look for:
- `tests/` directory at crate root — integration tests against the public API.
- `mod tests` at the bottom of source files — unit tests; often have private-API exercises.
- Doc-tests in `///` comments — canonical usage examples.

When a function's behavior is unclear, find a test that uses it.

---

## 10. Bazel-specific patterns (recap from Module 22)

Reading a Bazel-built repo:

```python
rust_library(
    name = "user_service",
    srcs = glob(["src/**/*.rs"]),
    deps = [
        "//common/types:types",
        "//common/db:db",
        "@crates//:tokio",
        "@crates//:axum",
        "@crates//:serde",
    ],
    proc_macro_deps = [
        "@crates//:async_trait",
        "@crates//:serde_derive",
    ],
    visibility = ["//services:__subpackages__"],
)
```

Key lookups:
- `srcs` — what's compiled.
- `deps` — runtime deps. Internal targets (`//path:name`) and external crates (`@crates//:NAME`).
- `proc_macro_deps` — proc-macro crates (separated because of how Bazel handles them).
- `visibility` — who can depend on this. Restrictive visibility = "internal-only".

Run `bazel query "deps(//path:target)"` to see the full transitive dependency graph; `bazel query "rdeps(//..., //path:target)"` to see who depends on a target.

---

## 11. Tips for finding things fast

- **`cargo tree`** — the dependency tree of a Cargo workspace. Useful when looking for "who pulls in this version of `tokio`?".
- **`cargo expand`** — see what macros generate.
- **`rust-analyzer` in your IDE** — Ctrl-click to definitions, find usages, rename across the workspace.
- **`grep -r "fn name"` / `rg "fn name"`** — when navigation isn't enough.
- **`cargo doc --open`** — beautifully cross-linked HTML for every crate in your workspace and all dependencies.

---

## 12. Common mysteries and how to resolve them

> "I can't find where this trait method is implemented."

It's probably:
- A trait object — `dyn Trait` dispatched at runtime. Find all `impl Trait for ...` (rust-analyzer's "Find implementations").
- An auto-impl from a derive macro — `cargo expand` to see.
- An async-trait macro — same.

> "This file imports a type I can't find."

Search by the type name. If it's generated (e.g. by `sqlx::query!` or by a `build.rs`), check `target/` or `bazel-bin/`. For schema-generated types (Diesel), it's in `schema.rs`.

> "Lots of `#[cfg(...)]` — what's compiled?"

Run `cargo expand --features X` or check `Cargo.toml` for the default features. `#[cfg(feature = "...")]`, `#[cfg(target_os = "...")]`, `#[cfg(test)]` selectively include/exclude code at compile time.

> "Compile is slow."

Common causes:
- Heavy proc-macro deps (serde_derive, async_trait).
- Many small dependencies (cold compile).
- Debug profile without optimized deps.

Solutions in Module 22 (`opt-level = 3` for deps, `cargo check` for iteration, `sccache`).

> "`async` function returns `impl Future<Output = ...>` but I see `Pin<Box<dyn Future>>`."

The latter is type-erased — used when you can't propagate a generic / `impl Trait` (e.g., trait method returning a future before async-fn-in-trait was stable, or for trait objects). Inside it's the same future.

---

## 13. The "read a service from cold" pattern

A short checklist that gets you to productive in ~30 minutes for a typical service:

1. Open `Cargo.toml` / `BUILD.bazel`. Note dependencies. Identify if it's an Axum service, a CLI, a worker, etc.
2. Open `src/main.rs`. Read top-to-bottom — the bootstrap is usually one screenful.
3. Open the router. List the routes. Pick the most central one.
4. Trace one request: handler → service → repo. Note the types crossed.
5. Look at the tests for that vertical slice.
6. By now you know enough to make a small change and run `cargo test`.

After 2–3 services, the patterns repeat — every Tokio-based service has the same shape.

---

## 14. Try this

1. Pick an open-source Rust web service from GitHub (axum-based; many examples on github.com/tokio-rs/axum). Build it. Run its tests. Trace one request handler.
2. Run `cargo expand` on a file that uses `#[derive(Serialize, Deserialize)]`. Skim the generated code.
3. Use `cargo tree -i tokio` to find which crates pull in `tokio`. Check the version.
4. (If you have access to a Bazel-built Rust repo) read a `BUILD.bazel`. Identify the `srcs`, `deps`, `visibility`. Run `bazel query "rdeps(//..., //some/lib:lib)"`.

---

**Next:** [Module 28 — Competitive programming in Rust](./28-competitive-programming.md)
