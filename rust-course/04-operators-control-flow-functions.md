# Module 04 — Operators, Control Flow, Functions

> Goal: write any imperative logic in Rust — arithmetic, conditionals, loops, functions. Internalize one big idea: **almost everything is an expression**. `if`, `match`, blocks — they all produce values. This is what makes Rust feel different from C/Java even at the imperative level.

---

## 1. Operators

Mostly conventional. The categories:

### 1.1 Arithmetic

`+ - * / %` — work on numeric types of the same type (no implicit promotion!).

```rust
let a: i32 = 7 / 2;          // 3 (integer division, truncates)
let b: f64 = 7.0 / 2.0;      // 3.5
// let c = 7 / 2.0;          // ERROR — i32 / f64 mismatch
let c = 7.0_f64 / 2.0;       // 3.5
```

- `/` integer truncates toward zero.
- `%` follows dividend's sign.
- **Integer overflow panics in debug, wraps in release.** Use `checked_*`, `wrapping_*`, `saturating_*`, `overflowing_*` for explicit semantics:
  ```rust
  let x: u8 = 255;
  x.checked_add(1);           // None
  x.wrapping_add(1);          // 0
  x.saturating_add(1);        // 255
  x.overflowing_add(1);       // (0, true)
  ```
- Division by zero panics.

There's no `++` or `--`. Use `x += 1`.

### 1.2 Comparison

`< <= > >= == !=`. Produce `bool`. Work on any type implementing `PartialOrd` / `PartialEq` (Module 12).

```rust
3 < 5                       // true
"abc" == "abc"              // true (strings are compared by content)
3.14 != f64::NAN            // true (NaN != anything, including itself)
```

`==` always means *logical equality*. There's no separate "identity" operator — references are *the* way to talk about identity.

### 1.3 Logical

- `&&`, `||` — short-circuit, only on `bool`.
- `!` — logical not.
- `&`, `|`, `^`, `~` (er, `!` for not) — bitwise on integers.
- `<<`, `>>` — shifts. Right shift is *arithmetic on signed*, *logical on unsigned* — the type tells you.

```rust
if x.is_some() && x.unwrap() > 0 { ... }  // short-circuits
let bits = 0b1010 & 0b0110;                // 0b0010
```

### 1.4 Assignment

`= += -= *= /= %= &= |= ^= <<= >>=`. Assignment is a **statement**, not an expression — `(x = 5)` doesn't yield a value (unlike C). This avoids the classic `if (x = 5)` typo.

### 1.5 The dot — methods and field access

```rust
struct Point { x: i32, y: i32 }
let p = Point { x: 3, y: 4 };
let dx = p.x;              // field access
let s = format!("{:?}", p);  // method-like call (here a macro)
```

Same dot for fields and method calls. Compiler figures out which.

### 1.6 Range syntax

```rust
0..5            // half-open: 0, 1, 2, 3, 4
0..=5           // closed: 0..5 inclusive
..              // full range
0..             // from 0
..5             // up to (exclusive) 5
```

Used in slicing, `for` loops, etc.

---

## 2. Statements vs expressions — the central idea

A **statement** performs an action and returns no value. An **expression** evaluates to a value.

Rust is **expression-oriented**: most things you write are expressions.

```rust
let y = {                       // a block IS an expression
    let x = 3;
    x * 2                       // last expression — no semicolon — IS the block's value
};
// y == 6
```

Adding a `;` turns an expression into a statement (whose value is `()`):
```rust
let y = { let x = 3; x * 2; };  // y is () — note the trailing ;
```

In a function body, the last expression (no `;`) is the return value:
```rust
fn double(n: i32) -> i32 {
    n * 2          // no semicolon — this is the return value
}

fn double(n: i32) -> i32 {
    return n * 2;  // also fine, but un-idiomatic for the last expression
}
```

This shows up everywhere; learn to read the absence of `;`.

---

## 3. Control flow as expressions

### 3.1 `if` / `else`

```rust
let label = if n >= 0 { "non-negative" } else { "negative" };
```

Both arms must produce the same type. If you omit `else`, the type is `()` and that branch can only be a statement form.

Multiple branches:
```rust
let kind = if n < 0 { "neg" }
           else if n == 0 { "zero" }
           else { "pos" };
```

The condition must be `bool` — there's no implicit truthiness. `if 1 { ... }` doesn't compile.

### 3.2 `match` — pattern matching

`match` is the workhorse. Like a `switch` on steroids — exhaustive, type-aware, and an expression.

```rust
let n = 3;
let label = match n {
    0           => "zero",
    1 | 2 | 3   => "small",
    4..=10      => "medium",
    _           => "other",        // wildcard; required if not exhaustive
};
```

Match against:
- literals (`0`, `"hi"`),
- ranges (`1..=10`),
- wildcards (`_`),
- variants of an enum (Module 09),
- guards (`n if n > 0 => ...`),
- destructured tuples / structs / enums.

Match must be **exhaustive** — every possible value covered. The compiler checks this. Adding a new enum variant later → compile error if any `match` was missing it.

```rust
let v = Some(3);
let n = match v {
    Some(x) => x,
    None    => 0,
};
```

### 3.3 `if let`, `while let`, `let ... else`

When you only care about *one* pattern:
```rust
if let Some(x) = some_optional {
    println!("got {}", x);
}

while let Some(top) = stack.pop() {
    process(top);
}

// let ... else — Rust 1.65+
let Some(x) = some_optional else {
    return Err("nope");
};
// x is in scope from here on
```

Use these to avoid `match` boilerplate when you only handle one branch.

### 3.4 Loops

Three kinds:

```rust
loop {                       // infinite; break with `break`
    if done() { break; }
}

while cond { ... }

for x in xs { ... }          // works on anything implementing IntoIterator
```

`loop` can produce a value — `break value;`:
```rust
let result = loop {
    if condition { break 42; }
};
// result == 42
```

`for` is for iterators (Module 15) — it works over `Vec`, slices, ranges, your own iterators. Range form: `for i in 0..n { ... }`.

`break` and `continue` work normally. Labels for nested loops:
```rust
'outer: for i in 0..n {
    for j in 0..m {
        if condition { break 'outer; }
    }
}
```

---

## 4. Functions

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

Anatomy:
- `fn` keyword.
- Parameters: `name: type`, comma-separated.
- Return type after `->` (omit for `()`).
- Body is a block (an expression).

You can have multiple functions per file, in any order — they're not declaration-before-use like C.

### 4.1 Calling

```rust
let s = add(2, 3);
```

Same as everywhere. No `()` for zero-arg calls is **not** allowed: `f()` is the call; `f` is a function pointer / function item.

### 4.2 Returning

The last expression of the body is the return value. Or `return value;` early:
```rust
fn first_positive(xs: &[i32]) -> Option<i32> {
    for &x in xs {
        if x > 0 { return Some(x); }
    }
    None       // last expression of the function body
}
```

### 4.3 No default arguments, no overloading

Rust has neither. To get default-like behavior, use:
- `Option<T>` for parameters that are sometimes "absent",
- builder patterns (Module 12),
- the `Default` trait (Module 12).

For overloading, use **traits** (Module 12) — multiple types implement the same trait method.

### 4.4 Function pointers and closures (preview)

Functions are first-class values:
```rust
fn add(a: i32, b: i32) -> i32 { a + b }
let f: fn(i32, i32) -> i32 = add;
f(2, 3);                         // 5
```

Closures (anonymous functions that can capture variables) — Module 15:
```rust
let n = 10;
let add_n = |x| x + n;
add_n(5);                        // 15
```

### 4.5 Generics (preview)

```rust
fn max<T: PartialOrd>(a: T, b: T) -> T {
    if a > b { a } else { b }
}
```

Module 11 covers generics; Module 12 covers traits like `PartialOrd`.

---

## 5. Pass-by-value, pass-by-reference

By default, function parameters are **moved** (for non-`Copy` types) or **copied** (for `Copy` types — primitives, `bool`, `char`, fixed-size arrays of Copy, tuples of Copy). Module 05 explains in depth.

```rust
fn takes_string(s: String) { ... }       // takes ownership
fn borrows_string(s: &String) { ... }    // borrows; caller still owns
fn mutates_string(s: &mut String) { ... } // borrows mutably

let s = String::from("hi");
borrows_string(&s);                      // pass a reference
// takes_string(s);                      // would move s; can't use s after
```

The reference/borrow vocabulary dominates Rust function signatures. You'll learn to read them at a glance after Modules 05–07.

---

## 6. The `?` operator (preview)

In a function returning `Result<T, E>` or `Option<T>`, the `?` operator early-returns on error / None:

```rust
fn parse_two(a: &str, b: &str) -> Result<i32, std::num::ParseIntError> {
    let x = a.parse::<i32>()?;       // returns Err if a doesn't parse
    let y = b.parse::<i32>()?;
    Ok(x + y)
}
```

Module 14 covers it fully — but you'll see it constantly, so register it now.

---

## 7. A worked example

```rust
fn main() {
    let n = 15;
    for i in 1..=n {
        println!("{}", label(i));
    }
}

fn label(i: i32) -> String {
    let three = i % 3 == 0;
    let five  = i % 5 == 0;

    match (three, five) {
        (true,  true)  => "FizzBuzz".to_string(),
        (true,  false) => "Fizz".to_string(),
        (false, true)  => "Buzz".to_string(),
        (false, false) => i.to_string(),
    }
}
```

Notice:
- `match` on a tuple `(bool, bool)` — clean way to express the four cases.
- `String::to_string()` and `i32::to_string()` both convert into a `String`.
- The function returns `String`, the last expression of the `match` arm.

---

## 8. Building habits

- **Prefer `match` to chained `if`s** when discriminating on a value.
- **Use blocks as expressions** when an intermediate computation needs a fresh scope:
  ```rust
  let answer = {
      let a = compute_a();
      let b = compute_b();
      a + b
  };
  ```
- **Don't sprinkle `return`.** Make the last expression the return value. `return` is for early returns.
- **Use `if let` / `while let`** when only one variant matters.
- **Range form `for i in 0..n`** — note exclusive upper bound. `for i in 0..=n` for inclusive.
- **Always handle the wildcard `_`** in non-exhaustive matches, or be explicit about every variant.

---

## 9. Try this

1. Implement `fn is_prime(n: u32) -> bool` iteratively, checking divisors up to `(n as f64).sqrt() as u32`. Edge cases: `n < 2`.
2. Implement `fn primes_up_to(n: u32) -> Vec<u32>` using the Sieve of Eratosthenes (without thinking about ownership — just `Vec<bool>` + indexing).
3. Convert this `if/else` chain to a `match` expression on a tuple:
   ```rust
   let label;
   if h < 6 { label = "asleep"; }
   else if h < 12 { label = "morning"; }
   else if h < 18 { label = "afternoon"; }
   else { label = "evening"; }
   ```
4. Predict the type and value of:
   ```rust
   let x = if true { 1 } else { 2.0 };
   ```
   (Hint: it doesn't compile — both arms must be the same type.)

---

**Next:** [Module 05 — Ownership](./05-ownership.md)
