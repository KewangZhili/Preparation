# Module 14 — Error Handling: `Result`, `Option`, `?`, custom errors

> Goal: handle errors the Rust way. Understand the difference between *recoverable* errors (`Result`) and *unrecoverable* panics, the `?` operator, how to design your own error types, and when to reach for `anyhow` or `thiserror`.

Rust has no exceptions. There's no `try`/`catch`. Errors are **values** returned from functions, propagated explicitly. This is one of the language's biggest distinguishing features and one of the easiest to use once internalized.

---

## 1. Two kinds of errors

- **Recoverable** — something the caller might handle: a missing file, a parse failure, a network timeout. Use `Result<T, E>`.
- **Unrecoverable** — a bug or impossible state: index out of bounds, integer division by zero, `unwrap` on `None`. Triggers a **panic**, which by default unwinds and aborts the thread.

Don't conflate them. Recoverable errors should propagate as `Result`. Panics signal "this should never happen" — the caller can't usefully handle them.

---

## 2. `Result<T, E>` — the recoverable error type

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

A function that can fail returns a `Result`:

```rust
use std::num::ParseIntError;

fn parse_age(s: &str) -> Result<u32, ParseIntError> {
    s.parse::<u32>()
}

match parse_age("30") {
    Ok(n)  => println!("age = {}", n),
    Err(e) => println!("oops: {}", e),
}
```

The signature `Result<u32, ParseIntError>` says: "I succeed with a `u32`, or fail with a `ParseIntError`." The caller must inspect the result before using it.

### 2.1 Common `Result` methods

```rust
result.is_ok();  result.is_err();
result.unwrap();           // panics on Err — only when impossible to fail
result.expect("message");   // panics with custom message
result.unwrap_or(default);
result.unwrap_or_else(|e| compute_default(e));
result.unwrap_or_default(); // T::default()

result.ok();                // Result<T, E> -> Option<T>
result.err();               // Result<T, E> -> Option<E>

result.map(|x| x + 1);                    // Result<T, E> -> Result<U, E>
result.map_err(|e| MyErr::Wrap(e));       // Result<T, E> -> Result<T, U>
result.and_then(|x| f(x));                // chain another fallible op

result?;                                   // see §4
```

`map_err` is the workhorse of converting between error types.

---

## 3. `Option<T>` — absence as data

`Option<T>` is structurally similar to `Result<T, ()>` — but with different conventions. Use `Option` for "absent" (no error reason); use `Result` for "failed" (with reason).

```rust
enum Option<T> {
    Some(T),
    None,
}

fn first_even(xs: &[i32]) -> Option<i32> {
    xs.iter().copied().find(|&x| x % 2 == 0)
}
```

Same family of methods (`unwrap`, `map`, `and_then`, `unwrap_or`, etc.). Plus `Option::ok_or(err)` to convert an `Option` into a `Result` by attaching an error:

```rust
let x: Result<u32, &str> = some_optional.ok_or("missing");
```

---

## 4. The `?` operator — propagate errors concisely

In a function returning `Result<T, E>` (or `Option<T>`), the `?` operator unpacks `Ok(x)` to `x` and on `Err(e)` immediately returns `Err(e)`:

```rust
fn read_and_parse(path: &str) -> Result<u32, Box<dyn std::error::Error>> {
    let contents = std::fs::read_to_string(path)?;     // returns Err if read fails
    let n = contents.trim().parse::<u32>()?;            // returns Err if parse fails
    Ok(n)
}
```

`?` is shorthand for:
```rust
let contents = match std::fs::read_to_string(path) {
    Ok(c) => c,
    Err(e) => return Err(e.into()),
};
```

### 4.1 The `From` magic

`?` calls `.into()` on the error before returning. So if your function returns `Result<T, E>` and you `?` something that returns `Result<T, F>`, you need `impl From<F> for E` somewhere — Rust converts the inner error into your function's error type automatically.

This is why most idiomatic error handling looks like:
- One error type per crate / module.
- `From` impls for every error type that funnels into it.
- `?` everywhere.

The result is concise and explicit propagation without manual matching.

`?` works on `Option` too: `Some(x)?` produces `x`; `None?` returns `None`.

You can mix them with `.ok_or(...)` to convert.

---

## 5. Designing your own error type

A small library typically defines an `Error` enum:

```rust
#[derive(Debug)]
pub enum AppError {
    Io(std::io::Error),
    Parse(std::num::ParseIntError),
    NotFound(String),
    InvalidConfig(String),
}

impl std::fmt::Display for AppError {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        match self {
            AppError::Io(e)             => write!(f, "I/O error: {}", e),
            AppError::Parse(e)          => write!(f, "parse error: {}", e),
            AppError::NotFound(name)    => write!(f, "not found: {}", name),
            AppError::InvalidConfig(s)  => write!(f, "invalid config: {}", s),
        }
    }
}

impl std::error::Error for AppError {}

// From impls so `?` works
impl From<std::io::Error>             for AppError { fn from(e: std::io::Error)             -> Self { AppError::Io(e) } }
impl From<std::num::ParseIntError>    for AppError { fn from(e: std::num::ParseIntError)    -> Self { AppError::Parse(e) } }
```

Now functions returning `Result<T, AppError>` can `?` any operation whose error converts via `From`.

That's a lot of boilerplate. Two crates make it tolerable.

---

## 6. `thiserror` — derive your error types

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("parse error: {0}")]
    Parse(#[from] std::num::ParseIntError),

    #[error("not found: {0}")]
    NotFound(String),

    #[error("invalid config: {0}")]
    InvalidConfig(String),
}
```

`#[error("...")]` provides the `Display` impl. `#[from]` generates the `From` impl. Same shape as the hand-rolled version, much shorter.

`thiserror` is the standard for **library** crates — you want named, structured error variants users can match on.

---

## 7. `anyhow` — for binary crates / application code

Sometimes you don't care about precise error types — you just want to propagate "anything that went wrong" with a stack-trace-like context chain. `anyhow::Error` is a type-erased error that wraps anything implementing `std::error::Error`:

```rust
use anyhow::{Context, Result};

fn load_config(path: &str) -> Result<Config> {
    let text = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read config at {}", path))?;
    let cfg: Config = toml::from_str(&text)
        .context("failed to parse config")?;
    Ok(cfg)
}
```

`anyhow::Result<T>` is `Result<T, anyhow::Error>`. `.context(...)` attaches a human-readable description; on error you get a chain like:

```
Error: failed to parse config

Caused by:
    expected `=`, found `:` at line 3 column 12
```

The convention:
- **Library crates** — `thiserror` for structured errors that callers can match.
- **Application crates** — `anyhow` for ergonomic propagation with context.

You'll see both in the same codebase: a library returns `Result<_, MyError>`; the binary `?`-propagates and wraps in `anyhow::Error` at the top.

---

## 8. Panics and `unwrap`

A panic is for "I claim this can't fail; if it does, that's a bug":

```rust
let v = vec![1, 2, 3];
let first = v[0];                 // panics if v is empty (here, won't be)

let n: i32 = "42".parse().unwrap();   // panics if parse fails
let n: i32 = "42".parse().expect("must be a valid number");
```

`unwrap` and `expect` are common but easy to misuse. Use them when:
- Failure is genuinely impossible (constants, post-validation checks).
- In tests, where panicking is the right outcome of an unexpected error.
- In quick scripts, where ergonomics beats robustness.

In production code, **prefer `?` and `Result`**.

### 8.1 `panic!`, `unreachable!`, `todo!`, `unimplemented!`

```rust
panic!("something blew up: {:?}", x);
unreachable!("we proved this branch can't run");
todo!();                        // placeholder: panics with "not yet implemented"
unimplemented!();
```

They all panic. The variants self-document intent. `todo!()` is great while developing — the compiler doesn't complain about "missing arms" if you use it.

### 8.2 Backtraces

`RUST_BACKTRACE=1 cargo run` for full backtraces. `RUST_BACKTRACE=full` for verbose. In production binaries, ensure `debug = true` (or `debug = "line-tables-only"`) in the release profile to get useful backtraces without bloating the binary too much.

---

## 9. `panic = "abort"` vs `unwind`

By default a panic *unwinds* the stack — running every frame's destructors — then aborts the thread. With `panic = "abort"` in `Cargo.toml`, panics call `abort()` immediately. Smaller binary; no destructor runs (lost the chance to clean up). Common in embedded or where every byte matters.

Application code typically uses unwinding (the default).

---

## 10. `try` blocks (nightly)

A nightly-only feature lets you write a `try { ... }` block that produces a `Result`:
```rust
let result: Result<_, MyErr> = try {
    let a = step1()?;
    let b = step2(a)?;
    b * 2
};
```

Useful for "do several `?` operations and catch only this group" without making a separate function. Stable Rust uses an explicit `(|| -> Result<_, _> { ... })()` pattern.

---

## 11. `?` and `Option`

The `?` operator works on `Option`, returning `None` early:

```rust
fn first_word_len(s: &str) -> Option<usize> {
    let space = s.find(' ')?;     // None? early return None
    Some(space)
}
```

You can mix with `Result` only if you convert one to the other (`.ok_or(...)` or `.ok()`).

---

## 12. Idioms and best practices

### 12.1 Don't `unwrap` on user input

```rust
let n: i32 = args[1].parse().unwrap();    // panic on bad input — bad UX
```

Either:
```rust
let n: i32 = args[1].parse()?;             // propagate Result
let n: i32 = args[1].parse().expect("expected an integer first arg");  // friendlier
```

### 12.2 Convert errors at boundaries

If a low-level function returns `Result<T, IoError>`, your high-level function probably wants `Result<T, AppError>`. The `From` + `?` machinery does this once you have the impls.

### 12.3 Add context, not just types

`anyhow::Context` adds a description without changing the underlying error. The user sees the chain. Without context, "permission denied" leaves the reader guessing which file.

### 12.4 Don't return `String` errors

`Result<T, String>` works but loses structure. Prefer enums or `anyhow::Error`. Only use `String` errors for trivial scripts.

### 12.5 Match on errors when you mean to handle them

```rust
match read_file(p) {
    Ok(s) => process(s),
    Err(AppError::NotFound(_)) => println!("missing — using defaults"),
    Err(other) => return Err(other),
}
```

Pattern matching on error variants is the typed equivalent of catching specific exceptions.

---

## 13. A complete worked example

```rust
use anyhow::{Context, Result};
use std::collections::HashMap;
use std::fs;

#[derive(Debug, Clone)]
struct Config {
    name: String,
    timeout_ms: u64,
}

fn load_config(path: &str) -> Result<Config> {
    let text = fs::read_to_string(path)
        .with_context(|| format!("could not read config at {}", path))?;
    let mut map: HashMap<String, String> = HashMap::new();
    for (i, line) in text.lines().enumerate() {
        let line = line.trim();
        if line.is_empty() || line.starts_with('#') { continue; }
        let (k, v) = line.split_once('=').with_context(||
            format!("bad config syntax at line {}: '{}'", i + 1, line))?;
        map.insert(k.trim().to_string(), v.trim().to_string());
    }
    let name = map.remove("name").context("missing 'name'")?;
    let timeout_ms = map.remove("timeout_ms")
        .context("missing 'timeout_ms'")?
        .parse::<u64>()
        .context("timeout_ms must be a number")?;
    Ok(Config { name, timeout_ms })
}

fn main() -> Result<()> {
    let cfg = load_config("app.cfg")?;
    println!("{:?}", cfg);
    Ok(())
}
```

`main` returns `Result<()>` — Rust prints the error chain on `Err`. Every step that can fail uses `?` with `.context(...)` to attach a human-readable location.

---

## 14. Try this

1. Write `fn parse_pair(s: &str) -> Result<(i32, i32), Box<dyn std::error::Error>>` parsing `"3,4"` into `(3, 4)`. Use `?`.
2. Convert a function returning `Result<T, MyError>` to use `thiserror`. Define the enum, derive `Error`, use `#[from]` for conversion.
3. In a binary, switch from `Result<T, MyError>` everywhere to `anyhow::Result<T>` with `.context(...)`. Notice how much shorter the code becomes.
4. Why does this print "1" only?
   ```rust
   fn run() -> Result<i32, &'static str> {
       println!("1");
       Err("nope")?;
       println!("2");
       Ok(0)
   }
   ```

---

**Next:** [Module 15 — Closures and iterators](./15-closures-iterators.md)
