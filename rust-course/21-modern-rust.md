# Module 21 — Modern Rust (Editions 2021 / 2024)

> Goal: catalog the language features that real-world modern code uses. Most are referenced individually elsewhere in the course; this module is a single-place reference for the post-2018 evolution.

---

## 1. Editions, briefly

Rust ships small breaking changes via *editions*:
- **2015** — initial.
- **2018** — `?` operator, `dyn Trait`, simpler module paths, `async`/`await` reservations.
- **2021** — disjoint closure captures, `IntoIterator` for arrays, smaller breaking adjustments.
- **2024** — bigger update; new lifetime defaults, `let-else` mainstreamed, `impl Trait` in more positions.

Crates declare their edition in `Cargo.toml`:
```toml
edition = "2021"
```

Crates of different editions interoperate fine. New crates use the latest stable.

---

## 2. `let-else` (Rust 1.65)

Bind-or-diverge in one statement:

```rust
let Some(user) = repo.find(id) else {
    return Err("not found".into());
};
// user in scope here
```

The `else` arm must diverge (return / break / panic / continue). Cleaner than `match` or `if let` when you only care about the success path.

---

## 3. `if let` chaining (stable in 2024)

Older Rust required nesting:
```rust
if let Some(x) = foo() {
    if let Some(y) = bar(&x) {
        if y > 0 { ... }
    }
}
```

Modern Rust:
```rust
if let Some(x) = foo() && let Some(y) = bar(&x) && y > 0 {
    ...
}
```

Concise multi-pattern matching with conditions.

---

## 4. Pattern matching for assignment

Destructure on `let`:
```rust
let (x, y) = pair;
let Point { x, y } = p;
let [first, .., last] = arr;
```

You'll see this constantly. It works wherever a pattern is allowed (function parameters, `match`, `if let`, etc.).

---

## 5. Generic associated types (GATs, Rust 1.65)

Associated types that are themselves generic:
```rust
trait Lender {
    type Item<'a> where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}
```

This lets traits express "I yield references with the lifetime tied to the call". Used heavily in the streaming-iterator pattern. Most application code never writes GATs; library authors do.

---

## 6. Async fn in trait (Rust 1.75)

Native, no macros:
```rust
trait Database {
    async fn get(&self, id: u64) -> Option<User>;
}
```

Before 1.75 you needed `#[async_trait]` to box the future. The native form has tradeoffs (especially around `dyn Trait`); for those cases the macro is still useful.

---

## 7. `impl Trait` in more positions

`impl Trait` started as a return-type sugar; it's spread:

- **Return position** — `fn make() -> impl Iterator<Item = i32>`.
- **Argument position** — `fn print(it: impl Iterator<Item = i32>)`.
- **Trait return position** (2024) — `trait Foo { fn make() -> impl Iterator; }`.

`impl Trait` resolves to a single concrete type per use. For a heterogeneous collection, use `Box<dyn Trait>`.

---

## 8. `#[derive]` on more things

You can derive:
- `Debug`, `Clone`, `Copy`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Default` — built-in derives.
- `Serialize`, `Deserialize` — via the `serde` crate.
- `Error` — via `thiserror`.
- Many domain-specific (`StructOpt`, `clap::Parser`, `From`, ...).

Modern Rust leans hard on derive macros. They're how you get the productivity of a high-level language without giving up zero-cost abstractions.

---

## 9. `#[non_exhaustive]`

Mark a struct or enum as expandable in future versions:
```rust
#[non_exhaustive]
pub enum Error {
    Io,
    Parse,
}
```

Downstream `match` *must* include `_ => ...` because more variants might be added later. Used in libraries to keep semver freedom.

---

## 10. Ranges everywhere

Range syntax keeps gaining places:
```rust
let n = 5;
match n {
    0..=4 => "small",
    5..=10 => "medium",
    _ => "big",
}

for i in 0..10 { ... }
let sub = &v[2..5];
let last_3 = &v[v.len() - 3..];
```

`..` (full), `a..b` (half-open), `a..=b` (inclusive), `a..` (open-ended), `..b` (open-start).

---

## 11. The `?` operator on `Option`

Initially `?` worked only on `Result`; now it works on `Option` too (and on any type implementing `Try`):
```rust
fn first_word_len(s: &str) -> Option<usize> {
    let i = s.find(' ')?;
    Some(i)
}
```

`?` also auto-converts errors via `From` — covered in Module 14.

---

## 12. Reserved keywords

Some keywords are reserved but unused (yet): `become`, `priv`, `unsized`, `virtual`, `do`, `final`, `override`. Don't use them as identifiers; the compiler complains.

`async`, `await`, `dyn`, `try` were promoted from reserved to active over time.

---

## 13. Inline format args (Rust 1.58)

You can refer to in-scope variables directly in format strings:
```rust
let name = "Alice";
let age = 30;
println!("{name} is {age}");
```

Saves typing for trivial cases. Doesn't work with arbitrary expressions — `println!("{x.field}")` doesn't; bind to a variable first.

---

## 14. `OnceCell` and `OnceLock` (Rust 1.70)

Lazy-init in `std`:
```rust
use std::sync::OnceLock;

static CONFIG: OnceLock<Config> = OnceLock::new();

fn config() -> &'static Config {
    CONFIG.get_or_init(|| load_config())
}
```

`OnceLock` for thread-safe globals; `OnceCell` for single-threaded. Replaces the `lazy_static` and `once_cell` crates for most uses (those crates still exist for older or niche needs).

---

## 15. `std::mem::take` and `std::mem::replace`

Useful idioms:
```rust
use std::mem;

// take ownership of a field, leaving Default::default() behind
let old = mem::take(&mut self.children);     // self.children = vec![]; returns the old vec

// replace with a specific value
let old = mem::replace(&mut self.state, State::Done);

// swap two values
mem::swap(&mut a, &mut b);
```

Solves "I need to move this thing out of `&mut self`" without breaking ownership.

---

## 16. `cargo` ergonomics

A few flags you'll come to use:
- `cargo check` — type/borrow-check, no codegen. Fast.
- `cargo clippy` — lints (lots of them). Run before pushing.
- `cargo fmt` — format with `rustfmt`. Configure your editor to format on save.
- `cargo test --doc` — run doc-test code blocks in your `///` comments.
- `cargo doc --open` — build and view crate documentation.
- `cargo tree` — dependency tree. Useful for diagnosing version conflicts.
- `cargo +nightly miri run` — Miri interpreter (catches UB in `unsafe` code).
- `cargo expand` (extension) — expand macros to see what they generate.
- `cargo bench` — run benchmarks (in `benches/`).

---

## 17. Things stabilized recently worth knowing

- **`std::iter::zip`** — alternative to `iter().zip(other)`.
- **`Iterator::is_sorted` / `is_sorted_by`** — checks ordering.
- **`array::from_fn`** — build `[T; N]` from a closure.
- **`bool::then` / `then_some`** — `cond.then_some(v)` returns `Some(v)` if `cond`, else `None`. Ergonomic for converting predicates to options.
- **`Result::inspect` / `inspect_err`** — observe a value without consuming. Like `peek` for `Result`.
- **`std::sync::LazyLock` (Rust 1.80)** — `OnceLock` + closure for once-then-static globals.

---

## 18. A worked example using modern features

```rust
use std::sync::LazyLock;
use std::collections::HashMap;

static GREETINGS: LazyLock<HashMap<&'static str, &'static str>> = LazyLock::new(|| {
    HashMap::from([
        ("en", "Hello"),
        ("as", "Namaskar"),
        ("fr", "Bonjour"),
    ])
});

#[derive(Debug)]
enum Greeting<'a> {
    Known { lang: &'a str, hello: &'a str },
    Unknown(&'a str),
}

fn greet(lang: &str) -> Greeting<'_> {
    let Some(&hello) = GREETINGS.get(lang) else {
        return Greeting::Unknown(lang);
    };
    Greeting::Known { lang, hello }
}

fn main() {
    for lang in ["en", "as", "??"] {
        let g = greet(lang);
        let label = match g {
            Greeting::Known { lang, hello } => format!("{lang}: {hello}"),
            Greeting::Unknown(l) => format!("{l}: ???"),
        };
        println!("{label}");
    }
}
```

`LazyLock` + closure init, `let-else`, inline format args, pattern destructuring. Compact, readable, idiomatic.

---

## 19. Try this

1. Convert this nested `if let` to chained `if let` + `&&`:
   ```rust
   if let Some(a) = foo() {
       if let Some(b) = bar(&a) {
           if b > 0 { println!("ok"); }
       }
   }
   ```
2. Convert a hand-rolled `lazy_static!` block to `OnceLock` (or `LazyLock` if your toolchain has it).
3. Convert an old `format!("{} {}", x, y)` to `format!("{x} {y}")`. When does this NOT work?
4. Use `mem::take` to extract a `Vec<i32>` field from `&mut self`, process it, and put a new vec back.

---

**Next:** [Module 22 — Build tools: Cargo and Bazel](./22-build-tools.md)
