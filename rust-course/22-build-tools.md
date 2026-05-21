# Module 22 — Build Tools: Cargo and Bazel `rules_rust`

> Goal: be productive with Cargo (the universal Rust build tool) and read/work with Bazel `rules_rust` (which SFDC and other large monorepos use). After this module you can navigate any Rust project's build.

---

## 1. Cargo — the everyday build tool

Cargo is one of Rust's quiet superpowers — single tool for compile, test, lint, format, doc, package, publish. Most Rust developers use it daily and rarely look beyond it.

### 1.1 Cargo's responsibilities

- **Build** — compile your code, parallelizing across CPU cores.
- **Dependency management** — fetch crates from `crates.io` (or git, or a registry).
- **Test runner** — `cargo test`.
- **Doc generator** — `cargo doc`.
- **Lockfile** — `Cargo.lock` records exact resolved versions.
- **Workspace coordination** — multi-package projects.

### 1.2 The package manifest — `Cargo.toml`

```toml
[package]
name = "my-app"
version = "0.1.0"
edition = "2021"
authors = ["You <you@example.com>"]
license = "MIT"
description = "Short summary"
repository = "https://github.com/you/my-app"

[dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
anyhow = "1"

[dev-dependencies]                       # only for tests
proptest = "1"

[build-dependencies]                     # for build.rs
cc = "1"

[features]
default = ["fast"]
fast = []
extra = ["serde"]                        # this feature pulls in serde

[profile.dev]
opt-level = 0
debug = true

[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
strip = "symbols"

[[bin]]
name = "tool"                            # additional binary at src/bin/tool.rs
```

### 1.3 Common commands

```
cargo new myapp                          # scaffold a binary
cargo new --lib mylib                    # scaffold a library
cargo init                               # scaffold in existing dir

cargo build                              # debug build
cargo build --release                    # release build
cargo run -- arg1 arg2                   # build and run, passing args
cargo run --release
cargo run --bin tool                     # specific binary in a workspace
cargo run --example demo                 # an example file in examples/

cargo check                              # type-check + borrow-check, no codegen
cargo test                               # run all tests
cargo test name                          # run tests matching `name`
cargo test --release                     # run tests with optimizations

cargo clippy                             # lints
cargo clippy --fix                       # apply machine-applicable suggestions
cargo fmt                                # format
cargo fmt --check                        # CI-friendly: fail if not formatted

cargo doc --open                         # build and open docs
cargo bench                              # run benchmarks (in benches/)

cargo update                             # bump dependencies within Cargo.toml ranges
cargo update -p serde                    # update one package
cargo tree                               # show full dep graph
cargo tree -i serde                      # show what depends on serde

cargo publish                            # publish to crates.io
```

### 1.4 Profiles

Profiles configure compilation:
- **`dev`** (`cargo build`) — `opt-level = 0`, full debug info, fast compile, slow runtime.
- **`release`** (`cargo build --release`) — `opt-level = 3`, fewer assertions, slow compile, fast runtime.
- **`test`** — used for `cargo test`. Inherits from `dev`.
- **`bench`** — used for `cargo bench`. Inherits from `release`.

Override in `Cargo.toml`:
```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1                        # fewer = better optimization, slower compile
debug = false                             # smaller binary
strip = "symbols"
panic = "abort"                           # smaller binary; no unwinding
```

A `dev-with-optimization` profile pattern is common for large dependencies that are too slow under `dev`:
```toml
[profile.dev.package."*"]                 # all dependencies
opt-level = 3                             # build deps optimized; your code stays unoptimized for fast iteration
```

### 1.5 Features

Features are compile-time flags. Define them, then gate code:

```toml
[features]
default = ["std"]
std = []
no_std = []
serde = ["dep:serde"]
```

```rust
#[cfg(feature = "serde")]
mod serde_impls { ... }
```

Crates in `[dependencies]` can have `optional = true` and only compile if a feature pulls them in. Features keep dependency trees small — you only pay for what you use.

### 1.6 Workspaces — multi-crate projects

Workspaces are how you scale past one crate. The repo root has a `Cargo.toml` that lists members:

```toml
[workspace]
members = ["api", "core", "db", "server"]
resolver = "2"

[workspace.dependencies]                  # shared deps with one version everywhere
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
```

Each member is a normal package; dependencies can use `serde.workspace = true` to reference the workspace versions.

```toml
# api/Cargo.toml
[dependencies]
serde.workspace = true
core = { path = "../core" }
```

Run `cargo build` from the root to build everything; `-p NAME` to target one member; `--all` to test all.

Workspaces share `Cargo.lock` and `target/`. Crates within a workspace depend on each other by `path` — local references that don't go through `crates.io`.

### 1.7 Cargo.lock — the version commitment

`Cargo.lock` records the exact version of every transitive dependency. **Commit it for binaries; ignore for libraries.**

For a binary, you want reproducible builds — anyone checking out should compile against the same versions you did. For a library, downstream packages will produce their own lockfiles; yours doesn't matter and would slow down updates.

`cargo update` recomputes the lockfile within `Cargo.toml`'s version ranges.

### 1.8 Build scripts — `build.rs`

A `build.rs` at the package root is compiled and run *before* the package's main code. Used to:
- Generate Rust code (parsers, bindings).
- Compile and link C/C++ via the `cc` crate.
- Invoke `bindgen` to produce FFI declarations.
- Emit `cargo:` directives (link flags, rerun-on-change rules).

```rust
// build.rs
fn main() {
    cc::Build::new()
        .file("src/native/foo.c")
        .compile("foo");
    println!("cargo:rerun-if-changed=src/native/foo.c");
}
```

You'll see this in crates that wrap native libraries.

### 1.9 Layout reminder

```
my-app/
├── Cargo.toml          ← manifest
├── Cargo.lock
├── build.rs            ← optional build script
├── src/
│   ├── lib.rs          ← library root (optional)
│   ├── main.rs         ← default binary
│   └── bin/
│       └── tool.rs     ← additional binary
├── tests/
│   └── integration.rs  ← integration tests
├── examples/
│   └── demo.rs         ← cargo run --example demo
├── benches/
│   └── bench.rs        ← cargo bench
└── target/             ← build output (gitignored)
```

---

## 2. Bazel `rules_rust` — the monorepo route

Big monorepos (Google internally, parts of Salesforce, etc.) use **Bazel** with `rules_rust` instead of Cargo. The trade: Bazel's hermetic builds, remote caching, and cross-language support, at the cost of some Rust-ecosystem ergonomics.

### 2.1 What it looks like

A directory has a `BUILD.bazel` file:

```python
load("@rules_rust//rust:defs.bzl", "rust_library", "rust_test", "rust_binary")

rust_library(
    name = "shop_lib",
    srcs = glob(["src/**/*.rs"]),
    crate_name = "shop",
    deps = [
        "//common/util:util_lib",
        "@crates//:serde",
        "@crates//:tokio",
    ],
    visibility = ["//visibility:public"],
    edition = "2021",
)

rust_test(
    name = "shop_test",
    crate = ":shop_lib",                              # in-crate unit tests
    deps = ["@crates//:proptest"],
)

rust_binary(
    name = "shop_main",
    srcs = ["src/main.rs"],
    deps = [":shop_lib", "@crates//:tokio"],
    edition = "2021",
)
```

Targets are addressed as `//path/to/pkg:target_name`.

### 2.2 External crates — `crate_universe`

Bazel doesn't run `cargo`. To pull in `crates.io` deps, the `crate_universe` extension reads a `Cargo.toml` (often a stub) and generates Bazel-friendly targets for every transitive dep:

```python
# in WORKSPACE or MODULE.bazel
crates_repository(
    name = "crates",
    cargo_lockfile = "//:Cargo.lock",
    manifests = ["//:Cargo.toml"],
)
```

After running the repo rule, `@crates//:serde`, `@crates//:tokio` etc. exist as targets. Add to `deps` on your library/binary.

### 2.3 Common commands

```
bazel build //services/shop:shop_main
bazel test //services/shop:shop_test
bazel run //services/shop:shop_main

bazel query "deps(//services/shop:shop_lib)"
bazel query "rdeps(//..., //common/util:util_lib)"   # who depends on this?
bazel test //... --test_output=errors                # all tests
```

### 2.4 Why monorepos pick Bazel

- **Hermetic builds** — declared inputs only; reproducible across machines.
- **Aggressive caching** — local + remote. Change one crate; only affected downstream rebuilds.
- **Polyglot** — same tool for Rust, Java, Go, Python, native code.
- **Visibility enforcement** — explicit `visibility` controls cross-package dependencies.
- **Massive parallelism** — distributed remote execution.

Cost: long ramp-up, less ecosystem support (debuggers, IDE integration), and explicit dependency management (no transitive auto-pull).

### 2.5 The pattern in real monorepos

You'll typically see:
- A `Cargo.toml` and `Cargo.lock` at the repo root for `crate_universe` to consume.
- Many small `BUILD.bazel` files — typically one per directory.
- `rust_library` for libraries, `rust_test` for tests, `rust_binary` for executables.
- `proc_macro` / `rust_proc_macro` for procedural macros.
- Generated targets for `serde`, `tokio`, etc., addressed as `@crates//:NAME`.

Reading these is mostly about scanning `deps` to see what a package uses and `visibility` to see what's exported.

---

## 3. Choosing — Cargo or Bazel?

For application code, libraries, most teams: **Cargo**. It's the default and ecosystem support is best.

For monorepos with thousands of files, multiple languages, strong build hermeticity requirements: **Bazel**. The investment pays off at scale.

If you're contributing to a codebase that already uses one, use that one.

---

## 4. Reading any project's build

A pattern that works:

1. Look for `Cargo.toml` (Cargo) or `BUILD.bazel` + `WORKSPACE`/`MODULE.bazel` (Bazel).
2. Find the binary target's main entry point — `src/main.rs` (Cargo) or `rust_binary`'s `srcs` (Bazel).
3. Skim dependencies to learn what frameworks the project uses.
4. Find the README or build docs for the actual run command. Standard ones (`cargo run`, `bazel build //path:target`) usually work.

---

## 5. Cargo cookbook — common needs

### 5.1 Adding a dependency

```
cargo add serde --features derive
cargo add tokio --features full
cargo add anyhow
cargo add proptest --dev
```

`cargo add` (built-in since Rust 1.62) edits `Cargo.toml`. Saves manual TOML editing.

### 5.2 Pinning a version

In `Cargo.toml`:
```toml
serde = "=1.0.197"           # exact
serde = "^1.0"                # 1.0.x or higher minor (default semver behavior)
serde = "1.0"                 # same as ^1.0
serde = "~1.0.197"            # 1.0.197 or higher patch
serde = ">=1.0, <2"           # explicit range
```

Default (no operator) is `^`, which permits compatible-update bumps.

### 5.3 Working on a local fork

```toml
[patch.crates-io]
serde = { path = "../my-fork-of-serde" }
```

Override any version of `serde` everywhere with your local version. Useful for debugging or temporary patches.

### 5.4 Cross-compilation

```
rustup target add aarch64-unknown-linux-gnu
cargo build --release --target aarch64-unknown-linux-gnu
```

Many projects use `cross` (a Docker-based tool) for hassle-free cross-builds.

### 5.5 Generating bindings or code

For C bindings, use `bindgen` in a `build.rs`. For other generated code, custom `build.rs` with `println!("cargo:rerun-if-changed=...")` for incremental support.

### 5.6 Speeding up builds

- Use `cargo check` instead of `cargo build` for "does it compile?".
- Set `[profile.dev.package."*"] opt-level = 3` to optimize dependencies (one-time cost).
- Use `sccache` or `mold` (linker) for incremental wins.
- Watch out for proc-macro-heavy crates (`serde_derive` etc.); they're often the bottleneck.

---

## 6. Try this

1. Scaffold a new Cargo binary, add `serde`, `tokio`, `anyhow`. Build, run, test.
2. Convert it to a workspace with two crates: a library `shared` and the binary `app`. The binary depends on the library by `path`.
3. Add `[profile.dev.package."*"] opt-level = 3` and time a fresh build vs no setting. Note the one-off compile time and the runtime improvement.
4. (If you have access to a Bazel-built repo) read a `BUILD.bazel` for a Rust target. Identify the `srcs`, `deps`, and `visibility`. Run `bazel test` on that target.

---

**Next:** [Module 23 — Testing](./23-testing.md)
