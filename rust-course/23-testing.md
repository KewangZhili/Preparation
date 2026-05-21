# Module 23 — Testing

> Goal: write good unit, integration, and property tests in Rust. Use `cargo test`, the `#[test]` attribute, `assert_eq!`, mocks (`mockall`), and property testing (`proptest`). After this you can read tests in any Rust codebase.

Rust's test story is built into the language and `cargo`. No separate test runner to install.

---

## 1. The test as a function

The simplest possible test:

```rust
fn add(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_two_numbers() {
        assert_eq!(add(2, 3), 5);
    }
}
```

Run:
```
$ cargo test
```

Mechanics:
- `#[test]` marks a test function.
- Tests live alongside the code they test, typically in a `mod tests { ... }` at the bottom of a module.
- `#[cfg(test)]` excludes the test module from non-test builds — so test code doesn't bloat your release binary.
- `use super::*;` imports the parent module so you can call its items.

A test passes if it returns normally; fails if it panics. `assert_eq!`, `assert!`, `assert_ne!` are macros that panic on failure with helpful messages.

---

## 2. Assertions

```rust
assert!(condition);                                    // panics if false
assert!(condition, "with message: {}", x);
assert_eq!(actual, expected);
assert_eq!(actual, expected, "with message");
assert_ne!(a, b);
```

`assert_eq!` compares with `==`. The values must implement `Debug` (so the failure message can print them) and `PartialEq`.

For floating point or other approximate matches, use `>=` / `<=` / `(a - b).abs() < epsilon`.

For richer assertions, the `pretty_assertions` crate replaces `assert_eq!` with one that prints colorized diffs — great for comparing structs.

---

## 3. Where tests live

Three locations:

### 3.1 Inline unit tests (most common)

```rust
// src/foo.rs
pub fn foo() -> i32 { 42 }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn returns_42() {
        assert_eq!(foo(), 42);
    }
}
```

Same file as the code. Has access to private items because it's in the same module.

### 3.2 Integration tests

```
tests/
├── api.rs
└── integration.rs
```

Each `.rs` file in `tests/` is compiled as a separate crate. Has access only to your library's *public* API:

```rust
// tests/api.rs
use my_crate::do_thing;

#[test]
fn end_to_end() {
    assert!(do_thing());
}
```

Integration tests verify your public API behaves correctly from the outside. Run alongside unit tests: `cargo test`.

For shared helpers between integration tests, put them in `tests/common/mod.rs` (note the `mod.rs`; `tests/common.rs` would itself be a test crate). Then `mod common;` in each test file.

### 3.3 Doc tests

Code blocks in `///` doc comments are run as tests:

```rust
/// Adds two numbers.
///
/// # Examples
///
/// ```
/// use my_crate::add;
/// assert_eq!(add(2, 3), 5);
/// ```
pub fn add(a: i32, b: i32) -> i32 { a + b }
```

`cargo test` runs these too. Doc tests serve double duty — they're examples in your docs *and* tests that prove the examples compile and work.

To skip a doc test (e.g., it does I/O), use `no_run`:
~~~~markdown
```no_run
let f = std::fs::File::open("/tmp/example")?;
```
~~~~

To not run as a test at all (just display), use `ignore`. To make it visible only as text, use `text`.

---

## 4. Common test attributes

```rust
#[test]
fn ok() { ... }

#[test]
#[should_panic]                          // expects to panic
fn always_fails() {
    panic!("expected");
}

#[test]
#[should_panic(expected = "balance")]    // expects panic message containing this
fn rejects_negative() {
    panic!("balance must be positive");
}

#[test]
#[ignore]                                // skipped unless you run with --ignored
fn slow_test() { ... }

#[test]
fn returns_result() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    assert_eq!(n, 42);
    Ok(())
}
```

The `Result`-returning test form lets you use `?` inside tests. Returning `Err` fails the test.

---

## 5. Filtering and configuration

```
cargo test                          # all tests
cargo test name                     # only tests with "name" in their path
cargo test --test integration       # only integration test file `integration.rs`
cargo test --doc                    # only doc tests
cargo test -- --nocapture           # show stdout/stderr from tests
cargo test -- --test-threads=1      # run sequentially (rarely needed)
cargo test --release                # run with optimizations
cargo test -- --ignored             # also run #[ignore] tests
```

By default tests run in parallel across threads, and stdout is captured (only printed on failure). The `-- --foo` after the bare double-dash passes `--foo` to the test binary.

---

## 6. Testing patterns

### 6.1 Arrange / Act / Assert

Same shape as everywhere:
```rust
#[test]
fn deposit_increases_balance() {
    // arrange
    let mut acc = Account::new("alice");

    // act
    acc.deposit(100);

    // assert
    assert_eq!(acc.balance(), 100);
}
```

### 6.2 Test fixtures

Rust doesn't have a built-in "setup" hook. Use functions:
```rust
fn make_account() -> Account {
    Account::new("alice")
}

#[test]
fn deposit_works() {
    let mut a = make_account();
    a.deposit(100);
    assert_eq!(a.balance(), 100);
}
```

For complex setups across many tests, the `rstest` crate provides Pytest-like fixtures and parameterization.

### 6.3 Parameterized tests

With `rstest`:
```rust
use rstest::rstest;

#[rstest]
#[case(1, 2, 3)]
#[case(0, 0, 0)]
#[case(-1, 1, 0)]
fn adds_correctly(#[case] a: i32, #[case] b: i32, #[case] expected: i32) {
    assert_eq!(add(a, b), expected);
}
```

Each `#[case]` becomes a separate test case in the report.

---

## 7. Mocking

Rust's preferred style is **trait-based dependency injection** rather than runtime monkey-patching.

```rust
trait Clock { fn now(&self) -> u64; }

struct SystemClock;
impl Clock for SystemClock {
    fn now(&self) -> u64 {
        std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH).unwrap().as_secs()
    }
}

struct Service<C: Clock> {
    clock: C,
}

impl<C: Clock> Service<C> {
    fn new(clock: C) -> Self { Service { clock } }
    fn timestamped_msg(&self) -> String {
        format!("at {}: hi", self.clock.now())
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    struct FixedClock(u64);
    impl Clock for FixedClock { fn now(&self) -> u64 { self.0 } }

    #[test]
    fn includes_timestamp() {
        let s = Service::new(FixedClock(1000));
        assert_eq!(s.timestamped_msg(), "at 1000: hi");
    }
}
```

Hand-written stub. Concise, no framework needed.

For more complex mocks (recording calls, expectations, sequence checks), the `mockall` crate generates mocks from traits:

```rust
#[cfg_attr(test, mockall::automock)]
trait Repository {
    fn find(&self, id: u64) -> Option<User>;
    fn save(&mut self, u: User);
}

#[cfg(test)]
mod tests {
    use super::*;
    use mockall::predicate::*;

    #[test]
    fn finds_user() {
        let mut mock = MockRepository::new();
        mock.expect_find()
            .with(eq(42))
            .times(1)
            .returning(|_| Some(User { id: 42, name: "x".into() }));

        assert!(mock.find(42).is_some());
    }
}
```

`mockall::automock` generates `MockRepository` automatically. `expect_*`, `with`, `times`, `returning` set up the mock's behavior. Verifies all expectations on drop.

Use mocks at boundaries (databases, HTTP clients, time, randomness). For pure logic, prefer real instances.

---

## 8. Property-based testing — `proptest`

Generate random inputs and assert properties hold for all of them:

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn add_is_commutative(a in any::<i32>(), b in any::<i32>()) {
        prop_assert_eq!(a.wrapping_add(b), b.wrapping_add(a));
    }

    #[test]
    fn parse_then_format_roundtrip(s in "[a-z]+") {
        prop_assert_eq!(parse(&s).format(), s);
    }
}
```

`proptest`:
- Generates inputs from strategies (`any::<i32>()`, regex strings, custom generators).
- Runs the test many times (default 256) with random inputs.
- On failure, **shrinks** the failing input to a minimal counterexample.
- Records seed for reproducible re-runs.

Property tests catch edge cases that example-based tests miss. Used heavily in libraries (parsers, data structures, algorithms).

---

## 9. Benchmarking

`cargo bench` runs benchmarks in `benches/`. The standard library's bench harness is unstable; in practice everyone uses **Criterion**:

```rust
// benches/my_bench.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn bench_fib(c: &mut Criterion) {
    c.bench_function("fib 20", |b| b.iter(|| fib(black_box(20))));
}

criterion_group!(benches, bench_fib);
criterion_main!(benches);

fn fib(n: u64) -> u64 {
    if n < 2 { n } else { fib(n - 1) + fib(n - 2) }
}
```

Criterion gives you statistical analysis, plots, regression detection across runs. `cargo bench` runs it.

`black_box` prevents the compiler from optimizing away the call (it would otherwise be constant-folded out for known inputs).

---

## 10. Async tests

`#[tokio::test]` (or `#[async_std::test]`):
```rust
#[tokio::test]
async fn fetches_user() {
    let result = async_fn().await;
    assert!(result.is_ok());
}
```

Works the same as `#[test]` but provides a Tokio runtime so `.await` works.

`#[tokio::test(flavor = "multi_thread")]` for multi-threaded runtime, `#[tokio::test(start_paused = true)]` for time-mocking.

---

## 11. Testing internals (private items)

Inline `mod tests` within a module sees private items. Integration tests (in `tests/`) can only use the public API. If you need to test something private, structure your code so it's exposed *to tests* via `pub(crate)` and the inline `mod tests` form.

---

## 12. Test organization in real codebases

A reasonable layout:
- **Inline `#[cfg(test)] mod tests { ... }`** — most unit tests.
- **`tests/`** directory — integration tests that exercise public API.
- **`benches/`** — Criterion benchmarks.
- **`examples/`** — runnable examples (also serve as a kind of test).
- **`proptest`** sprinkled where invariants matter — parsers, math, data structures.

---

## 13. A worked example — service with mocked dependency

```rust
// src/lib.rs
pub trait Greeter {
    fn greet(&self, name: &str) -> String;
}

pub struct EnglishGreeter;
impl Greeter for EnglishGreeter {
    fn greet(&self, name: &str) -> String { format!("Hello, {}!", name) }
}

pub struct Service<G: Greeter> {
    greeter: G,
}

impl<G: Greeter> Service<G> {
    pub fn new(greeter: G) -> Self { Service { greeter } }
    pub fn greet_all(&self, names: &[&str]) -> Vec<String> {
        names.iter().map(|n| self.greeter.greet(n)).collect()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    struct FakeGreeter;
    impl Greeter for FakeGreeter {
        fn greet(&self, name: &str) -> String { format!("Hi {}", name) }
    }

    #[test]
    fn greets_all_names() {
        let svc = Service::new(FakeGreeter);
        assert_eq!(svc.greet_all(&["Alice", "Bob"]), vec!["Hi Alice", "Hi Bob"]);
    }

    #[test]
    fn empty_input_yields_empty_output() {
        let svc = Service::new(FakeGreeter);
        assert_eq!(svc.greet_all(&[]).len(), 0);
    }
}
```

Generic over `Greeter`, so tests can swap in `FakeGreeter`. No framework needed for simple cases.

---

## 14. Idioms for clean tests

- **One concept per test.** Multiple `assert_eq!` are fine if they verify one concept; split otherwise.
- **No I/O in unit tests.** Mock or use `tempfile` + `tokio::test` for integration.
- **Keep test data inline** when it fits; use fixtures (`fn make_x()`) when shared.
- **Don't test the framework.** Trust that `Vec::push` works.
- **Test boundaries, not internals.** Public API behavior; private helpers are usually covered transitively.

---

## 15. Try this

1. Add `#[test]` for `BankAccount::deposit`, `withdraw`, `close`.
2. Add an integration test in `tests/api.rs` that uses your library's public API only.
3. Use `proptest!` to verify that for any `Vec<i32>`, sorting produces a sorted output.
4. Convert a hand-rolled stub to `mockall::automock`. Note the verbosity tradeoff.
5. Add a doc test in `///` showing canonical usage of one function.

---

**Next:** [Module 24 — Web services with Axum](./24-axum-web.md)
