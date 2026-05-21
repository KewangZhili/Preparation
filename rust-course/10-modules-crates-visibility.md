# Module 10 — Modules, Crates, Visibility

> Goal: organize code at scale. Understand the difference between *crates* (compilation units) and *modules* (namespaces inside a crate); the path syntax (`crate::`, `super::`, `self::`); the visibility model; and the conventional layouts you'll see in real projects.

---

## 1. The vocabulary, briefly

- **Package** — a directory with `Cargo.toml`. Can contain at most one library crate and any number of binary crates.
- **Crate** — a compilation unit. `cargo build` produces one `.rlib` (library) or one executable per crate.
- **Module** — a namespace inside a crate. Modules nest. They control visibility.
- **Path** — how you reference an item: `crate::network::server::Listener`.

Said differently: a package is a project; a crate is a compiled unit; a module is a *named scope* inside a crate.

---

## 2. Crate roots

Every crate has exactly one **root file**:
- For a binary crate: `src/main.rs`.
- For a library crate: `src/lib.rs`.

The crate root *is itself a module* — the top-level one, named `crate`. Everything inside it is the crate.

A package can have:
- One library crate (`src/lib.rs`).
- One default binary (`src/main.rs`, named after the package).
- Additional binaries (`src/bin/<name>.rs` — each its own root).
- Examples (`examples/<name>.rs`), benchmarks (`benches/<name>.rs`), integration tests (`tests/<name>.rs`).

Each of these is an independent crate.

---

## 3. Modules — declaring and laying out

A module is declared in source with `mod NAME`. The module's contents can either be inline:

```rust
// src/main.rs
mod greetings {
    pub fn hello() { println!("hello"); }
}

fn main() {
    greetings::hello();
}
```

…or in a separate file/directory:

```
src/
├── main.rs
└── greetings.rs                ← the contents of `mod greetings`
```

`main.rs`:
```rust
mod greetings;          // pulls in src/greetings.rs

fn main() {
    greetings::hello();
}
```

`greetings.rs`:
```rust
pub fn hello() { println!("hello"); }
```

The `mod greetings;` line **declares** the module. The compiler looks for the file. **A file is not a module unless declared.** This trips up beginners — adding `foo.rs` doesn't compile it; you need a `mod foo;` somewhere in the parent module.

---

## 4. Nested modules — two layouts

For a module that itself contains submodules:

**Modern layout (preferred):**
```
src/
├── lib.rs
└── network/
    ├── mod.rs       ← OR: src/network.rs (current preferred form)
    ├── client.rs
    └── server.rs
```

Modern Rust prefers a *file* + *directory*, not `mod.rs`:
```
src/
├── lib.rs
├── network.rs           ← the network module's body
└── network/
    ├── client.rs
    └── server.rs
```

In `lib.rs`:
```rust
mod network;
```

In `network.rs`:
```rust
pub mod client;
pub mod server;

pub fn connect() { ... }
```

In `network/client.rs`:
```rust
pub fn open() { ... }
```

Both layouts work. The newer style (without `mod.rs`) is preferred in new code; you'll see both in real projects.

---

## 5. Paths — referring to items

To use an item from another module, write its **path**.

```rust
crate::network::client::open();          // absolute: starts from crate root
self::sub::foo();                         // relative: from current module
super::sibling::foo();                    // relative: from parent module
```

Three keywords:
- `crate` — the crate root (top of the tree).
- `self` — the current module.
- `super` — the parent module (one level up).

### 5.1 `use` — bringing names into scope

```rust
use crate::network::client::open;
open();

use crate::network::client;            // shorter — bring the module
client::open();

use crate::network::client as net;     // alias
net::open();

use crate::network::*;                  // wildcard — discouraged in real code

// multiple from one path
use crate::network::{client, server};
use crate::network::server::Listener;
```

`use` is purely about adding shortcuts in the current scope. It doesn't move or copy code.

External crate items use the same syntax with the crate name as the root:
```rust
use std::collections::HashMap;
use serde::Serialize;
use my_dep::Thing;
```

`std` is the standard library, automatically available. `serde` and `my_dep` would need to be listed in `Cargo.toml`.

---

## 6. Visibility — `pub`, and the variants

By default, every item is **private** to its module — visible only inside the module that declares it.

Make it accessible from outside with `pub`:
```rust
pub fn open() { ... }
pub struct User { pub id: u64, name: String }
```

### 6.1 Granular `pub`

There are several variants:

```rust
pub                  // visible everywhere it can be referenced
pub(crate)           // visible everywhere in this crate
pub(super)           // visible to the parent module
pub(in path)         // visible to a specific path
pub(self) / no pub   // module-private (default)
```

The most common in real code:
- `pub` — for items that are part of your *crate's public API* (visible to dependents).
- `pub(crate)` — for items that are public *within* your crate, but you don't commit to as external API. Very common in library crates that have many internal helpers.
- *(no pub)* — module-private internals.

### 6.2 Field visibility

A `pub` struct doesn't mean its fields are public:
```rust
pub struct Account {
    pub id: u64,
    balance: u64,                  // still private to defining module
}
```

This is the core encapsulation tool — you can change `balance`'s representation without breaking external callers.

### 6.3 What "module" means for visibility

A child module **does not** automatically see its parent's private items. Visibility is strictly hierarchical.

```rust
mod outer {
    fn private_outer() {}

    pub mod inner {
        fn use_outer() {
            // super::private_outer();   // ERROR — private_outer is module-private to outer
        }
    }
}
```

If you want `inner` to access something in `outer`, mark it `pub(super)` or `pub(in crate::outer)`.

But the *parent* always sees the *child*'s public items. That's how parents expose children to the rest of the world.

---

## 7. Re-exports — `pub use`

You can re-export an item from one module under another path:

```rust
// src/lib.rs
mod implementation;

pub use implementation::Thing;       // expose Thing at the crate root
pub use implementation::helpers::*;
```

Now external users can write `mylib::Thing` instead of `mylib::implementation::Thing`. This decouples your *internal* layout from your *public* layout — refactor internals freely without breaking the API.

The pattern is everywhere in published crates:
```rust
// in serde
pub use serializer::*;
pub use deserializer::*;
```

---

## 8. The standard prelude

Some common items (`Option`, `Result`, `Vec`, `String`, `Box`, `Some`, `None`, `Ok`, `Err`, `Iterator`, …) are automatically imported in every Rust file via the **prelude**. You don't need `use std::option::Option;`.

A few non-prelude items you'll need explicit imports for: `HashMap`, `BTreeMap`, `Mutex`, `Arc`, etc.

You can define your own preludes for big crates — `pub mod prelude { pub use ...; }` — and users do `use mycrate::prelude::*;`. Common in Bevy, Diesel, and other large libraries.

---

## 9. External dependencies

In `Cargo.toml`:
```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
anyhow = "1"
```

After `cargo build`, the dependencies are downloaded, compiled, and made available. In code:
```rust
use serde::Serialize;
use tokio::time::sleep;
use anyhow::Result;
```

Crates can be:
- From [crates.io](https://crates.io) (the public registry; default).
- A path: `mycrate = { path = "../mycrate" }` (workspace local).
- A git repo: `mycrate = { git = "https://...", branch = "main" }`.
- A private registry (alternative-registries — common in monorepos).

### 9.1 Features

Crates can offer **features** — opt-in compile flags:

```toml
serde = { version = "1", features = ["derive"] }
```

`derive` enables `#[derive(Serialize)]`. Without it, you'd write `Serialize` impls by hand. Features keep dependency trees small — you only pay for what you use.

Your own crate can define features in `Cargo.toml`:
```toml
[features]
default = ["fast"]
fast = []
slow = []
```

In code:
```rust
#[cfg(feature = "fast")]
fn impl_a() { ... }

#[cfg(not(feature = "fast"))]
fn impl_a() { ... }
```

---

## 10. Workspaces — multi-crate packages

A *workspace* is a set of related crates building together with a shared `Cargo.lock` and `target/`. Common in real projects:

```
my-project/
├── Cargo.toml                 ← workspace root
├── Cargo.lock
├── target/
├── shared/
│   ├── Cargo.toml
│   └── src/lib.rs
├── api/
│   ├── Cargo.toml
│   └── src/lib.rs
└── server/
    ├── Cargo.toml
    └── src/main.rs
```

Workspace `Cargo.toml`:
```toml
[workspace]
members = ["shared", "api", "server"]
resolver = "2"
```

`server/Cargo.toml`:
```toml
[package]
name = "server"
version = "0.1.0"
edition = "2021"

[dependencies]
shared = { path = "../shared" }
api    = { path = "../api" }
tokio  = { version = "1", features = ["full"] }
```

Run `cargo build` from the workspace root to build all members. Run `cargo test -p shared` to test just one. Workspaces are how you scale Rust projects past a few hundred files.

---

## 11. The `pub use` pattern in practice — the facade

A common library shape:

```rust
// src/lib.rs
mod internal;

pub use internal::{Client, Server, Connection};   // expose a curated API
pub use internal::error::Error;
```

Internal layout can be anything. Users see a flat, stable surface.

Updating internal structure → bump the patch version. Changing the `pub use` set → semver-major.

---

## 12. Reading paths in real code

Patterns you'll see:

- `std::collections::HashMap` — full standard library path. The classics: `std::collections`, `std::sync`, `std::fs`, `std::io`, `std::net`, `std::time`.
- `crate::config::CONFIG` — within your own crate.
- `super::Foo` — refer to a sibling-or-parent. Common in `tests` submodules.
- `tokio::time::sleep` — external crate.
- `:: ` prefix (e.g. `::std::vec::Vec`) — fully-qualified to disambiguate; rare.

When you see `use serde::Serialize;`, both:
- `serde` is in `Cargo.toml`,
- the crate's root publicly exposes `Serialize`.

To find where a name is defined, follow `use` → the module path → check `pub use` re-exports if needed.

---

## 13. A worked example — small library + binary

```
shop/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── main.rs
│   ├── catalog.rs
│   └── catalog/
│       └── pricing.rs
```

`Cargo.toml`:
```toml
[package]
name = "shop"
version = "0.1.0"
edition = "2021"
```

`src/lib.rs`:
```rust
pub mod catalog;
```

`src/catalog.rs`:
```rust
pub mod pricing;

pub struct Item {
    pub sku: String,
    pub price_cents: u64,
}

impl Item {
    pub fn new(sku: &str, price_cents: u64) -> Self {
        Self { sku: sku.to_string(), price_cents }
    }
}
```

`src/catalog/pricing.rs`:
```rust
use crate::catalog::Item;

pub fn discount(item: &Item, percent: u32) -> u64 {
    item.price_cents * (100 - percent as u64) / 100
}
```

`src/main.rs`:
```rust
use shop::catalog::Item;
use shop::catalog::pricing::discount;

fn main() {
    let i = Item::new("SKU-1", 1000);
    println!("after 20%: {}", discount(&i, 20));
}
```

The package has both a library (`lib.rs`, exposing `catalog`) and a binary (`main.rs`, depending on the library by name). The binary's import path uses the package name as the crate root.

---

## 14. Try this

1. Convert a single-file program to use a module: extract some functions into `helpers.rs` and import them via `mod helpers;`.
2. Make a workspace with two crates: a library `math` and a binary `app` depending on `math`. Verify `cargo build` from the root builds both.
3. Why does this not compile? Fix it.
   ```rust
   // src/lib.rs
   pub mod a {
       fn helper() {}
       pub mod b {
           pub fn use_helper() { super::helper(); }
       }
   }
   ```
4. In a library crate, expose `Client` at the crate root via `pub use` even though it's defined three modules deep. Verify external code can write `mylib::Client`.

---

**Next:** [Module 11 — Generics](./11-generics.md)
