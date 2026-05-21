# Module 03 — Variables, Primitives, Mutability

> Goal: master the foundation — how variables work, what the primitive types are, why immutability is the default, and the difference between *shadowing* and *mutation*. Most "I tried to write idiomatic Rust" problems trace back to this chapter.

---

## 1. Declaring variables — `let`

```rust
let x = 5;            // immutable by default
let mut y = 5;        // mutable, opt-in via `mut`
y = 6;                // OK
// x = 6;             // ERROR: cannot assign twice to immutable variable

let z: i32 = 10;      // explicit type annotation
let w: f64 = 3.14;
```

Shape: `let [mut] name [: type] = expression;`.

Three rules to internalize:

- **Default is immutable.** This isn't `final` like Java's optional modifier — in Rust, every binding is immutable unless you write `mut`. Most variables don't need `mut`.
- **Type is inferred** from the right-hand side when possible. Annotate when the compiler can't decide (e.g., `let xs: Vec<i32> = Vec::new();` where the element type isn't otherwise known).
- **`let` introduces a new binding.** It's not "assign to a variable", it's "create a new variable". This matters for shadowing, below.

---

## 2. Mutability is per-binding, not per-value

`mut` lives on the binding, not on the value.

```rust
let s = String::from("hello");
// s.push_str(" world");        // ERROR — s is not declared mut

let mut s = String::from("hello");
s.push_str(" world");            // OK
```

When you pass values around (Module 05), mutability is *moved with the value*:
```rust
fn append_world(mut s: String) -> String {
    s.push_str(" world");
    s
}

let s = String::from("hello");          // s is immutable here
let s2 = append_world(s);                // ownership moves; the parameter binding is mut
println!("{}", s2);                      // "hello world"
```

The binding `mut s` inside the function is a fresh binding — it can be mutable even though the caller's binding wasn't. Mutability is not a property of the data; it's a property of access through a particular binding.

---

## 3. Shadowing

You can re-declare a variable with the same name. The new binding *shadows* the old one:

```rust
let x = 5;
let x = x + 1;             // x is a new binding; old x is hidden
let x = x * 2;
println!("{}", x);         // 12
```

This is **not mutation** — each `let x` creates a fresh binding (potentially with a different type):

```rust
let count = "5";                     // &str
let count: i32 = count.parse().unwrap();   // i32 — different type
```

You couldn't do that with `mut`:
```rust
let mut count = "5";
// count = 5;                        // ERROR — type mismatch
```

Shadowing is the idiomatic way to "transform" a value through several stages without naming each step. Use it freely.

---

## 4. Scalar (primitive) types

Rust's scalars are similar to C's, but with explicit sizes.

### 4.1 Integers

| Signed | Unsigned | Bits |
|---|---|---|
| `i8` | `u8` | 8 |
| `i16` | `u16` | 16 |
| `i32` | `u32` | 32 |
| `i64` | `u64` | 64 |
| `i128` | `u128` | 128 |
| `isize` | `usize` | pointer-width (32 or 64) |

`isize` / `usize` are pointer-width — same as `intptr_t`/`uintptr_t` in C. **`usize` is the type used for indexing**: `vec[i]` requires `i: usize`. This is one of the most common type mismatches when starting out.

Default integer type (when type can't be inferred): `i32`.

Literals:
```rust
let a = 100;              // i32 by default
let b = 100u32;           // explicit u32
let c = 100_000;          // underscores allowed
let d = 0x_FF_FF;         // hex
let e = 0b_0101;          // binary
let f = 0o_755;           // octal
let g = b'A';             // byte literal — u8 = 65
```

### 4.2 Floats

`f32` and `f64`. Default: `f64`.

```rust
let x: f64 = 3.14;
let y = 1.0;              // f64
let z = 1.0f32;           // f32 explicit
```

IEEE 754 semantics — same caveats as everywhere (`NaN != NaN`, etc.).

### 4.3 Bool

```rust
let t: bool = true;
let f: bool = false;
```

`bool` is one byte. Cannot be implicitly converted to `int` (no `if 1`).

### 4.4 Char

```rust
let c: char = 'a';
let heart: char = '❤';
let cjk: char = '中';
```

A `char` is **4 bytes** — a Unicode scalar value (any code point except surrogates). Compare to Java's 16-bit `char` which can't represent supplementary characters in a single value.

---

## 5. Compound primitives — tuples and arrays

### 5.1 Tuples

A fixed-length, heterogeneous record:

```rust
let pair: (i32, f64) = (5, 3.14);
let (x, y) = pair;                    // destructure
println!("{} {}", x, y);              // 5 3.14
let first = pair.0;                   // by index
let unit: () = ();                    // empty tuple — type "unit"
```

The empty tuple `()` is used for "no useful value" — like `void` in C/Java but a real type. Function with no return value implicitly returns `()`.

### 5.2 Arrays

Fixed-length, homogeneous, sized at compile time, lives on the stack:

```rust
let xs: [i32; 5] = [1, 2, 3, 4, 5];
let zeros = [0; 100];                  // 100 zeros
let len = xs.len();                    // 5
let first = xs[0];
// xs[10];                             // panics at runtime (out of bounds)
```

Array type is `[T; N]` where `N` is a compile-time constant. Length is part of the type — `[i32; 3]` and `[i32; 4]` are different types.

For dynamic length, use **`Vec<T>`** (Module 13). Arrays show up in fixed-size contexts: `[u8; 32]` for a hash, `[u8; 4]` for an IP, etc.

---

## 6. Type inference and annotation

Rust's inference is local — it looks at the function and figures things out. It can't always figure everything out:

```rust
let xs = Vec::new();          // ERROR: type annotations needed
xs.push(1);

// Either annotate the binding:
let mut xs: Vec<i32> = Vec::new();
xs.push(1);

// Or let usage pin it:
let mut xs = Vec::new();
xs.push(1i32);
```

Idiomatic style: annotate at the binding when needed; otherwise let inference work.

### 6.1 Numeric inference

If a numeric literal's type isn't constrained, Rust falls back to `i32` (integer) or `f64` (float). When ambiguous and used in arithmetic that requires a specific type, you'll get an error and need to annotate.

The "turbofish" `::<>` syntax is sometimes the way:
```rust
let n = "42".parse::<i32>().unwrap();
let n: i32 = "42".parse().unwrap();        // also fine
```

---

## 7. Conversions: no implicit numeric coercion

Unlike C/Java, Rust **does not implicitly convert** between numeric types — even widening:

```rust
let a: i32 = 100;
let b: i64 = a;          // ERROR
let b: i64 = a as i64;   // OK, explicit
let c = a as u8;         // OK, truncates
```

`as` is the cast operator. It's intentionally "ugly" so it stands out. Use it when you've thought about loss/sign issues.

For *fallible* conversions (might overflow), use `TryFrom`/`TryInto`:
```rust
let big: i64 = 1_000_000_000_000;
let small: i32 = big.try_into().unwrap();   // panics on overflow; or handle the Err
```

---

## 8. Constants and statics

### 8.1 `const`

```rust
const MAX_RETRIES: u32 = 3;
const PI: f64 = 3.14159;
```

- Type **must** be annotated.
- Value must be a *compile-time constant expression*.
- Inlined at every use site.
- Scope: usable wherever it's visible.

Use `const` for compile-time constants. Naming convention: `UPPER_SNAKE_CASE`.

### 8.2 `static`

```rust
static GREETING: &str = "hello";
static mut COUNTER: u32 = 0;       // requires `unsafe` to read or write
```

- One memory location for the entire program (global).
- `static mut` is **unsafe** to access — global mutable state breaks Rust's aliasing rules. Almost always wrong; use `Mutex` / `OnceLock` / `AtomicU32` instead (Module 16/18).

You'll see `static`s for things like global config, lookup tables, and lazily-initialized singletons (`OnceLock<T>` since Rust 1.70).

---

## 9. Default values

There is no implicit default value for a `let` binding. You must initialize before use:

```rust
let x: i32;
// println!("{}", x);          // ERROR — possibly uninitialized
x = 5;
println!("{}", x);              // OK
```

The compiler tracks initialization through control flow:
```rust
let x: i32;
if some_condition() {
    x = 10;
} else {
    x = 20;
}
println!("{}", x);              // OK — both branches initialize
```

For struct fields, types implementing `Default` provide a default value (`Default::default()` or `T::default()`). Module 12.

---

## 10. The unit type and the never type

Two unusual types worth knowing about now:

- `()` — the **unit type**. A type with exactly one value, also written `()`. Returned by functions that don't return anything useful.
- `!` — the **never type** ("bottom"). The type of expressions that *don't* return: `panic!()`, `loop {}`, `return`, `continue`, `break`. `!` coerces into any type, which is why this works:
  ```rust
  let x: i32 = if cond { 5 } else { panic!() };
  // panic!() has type !, which coerces to i32
  ```

You don't write `!` in regular code, but it explains why `panic!()` and `return` work in expression positions.

---

## 11. Operators (preview — Module 04 covers fully)

Mostly conventional. Worth noting now:

- Integer overflow **panics in debug mode**, **wraps in release mode**. Use `wrapping_add`, `checked_add`, `saturating_add`, `overflowing_add` for explicit behavior.
- Integer division by zero panics.
- `==` and `!=` work on most types via the `PartialEq` trait. No object identity vs equality distinction — `==` is always logical equality.
- `&&`, `||` short-circuit. `&`, `|` don't (and are also bitwise on integers).

---

## 12. A small worked example

```rust
fn main() {
    let mut total: u64 = 0;
    let xs = [10, 20, 30, 40, 50];

    for x in xs {
        total += x as u64;          // explicit cast i32 -> u64
    }

    let avg = total as f64 / xs.len() as f64;

    println!("total = {}, avg = {:.2}", total, avg);
}
```

Notes:
- `xs` is `[i32; 5]` (each literal is `i32` by default).
- `total: u64` — explicit because we want a wide accumulator.
- `x as u64` — explicit cast required.
- `xs.len()` returns `usize`; cast to `f64` for the division.
- `{:.2}` — format with 2 decimal places.

Output: `total = 150, avg = 30.00`.

---

## 13. Common beginner mistakes

- **Trying to mutate without `mut`.** Add `mut` or use shadowing.
- **Indexing with `i32` or `u32`.** Use `usize`. Or convert: `xs[i as usize]`.
- **Implicit numeric conversions expected.** Add `as` or `T::from(x)`.
- **`let x = 5; if x > 0 { let y = ...; } println!("{}", y);`** — `y` is out of scope after the `if`.
- **Using `i32::MAX + 1`.** Panics in debug, wraps in release. Use `checked_add` or `wrapping_add` for explicit semantics.

---

## 14. Try this

1. What's the difference between these two? Run them, predict, explain.
   ```rust
   let mut x = 5; let x = "hello";
   ```
   vs
   ```rust
   let x = 5; let x = "hello";
   ```

2. Why doesn't this compile? Fix it two ways (cast vs different types).
   ```rust
   let a: i32 = 5;
   let b: u32 = a;
   ```

3. Why does this print different things in debug vs release?
   ```rust
   let x: u8 = 255;
   let y = x + 1;
   println!("{}", y);
   ```
   Use `wrapping_add` to make the wrap explicit.

4. Predict the value of `s` after this:
   ```rust
   let s = "5";
   let s: i32 = s.parse().unwrap();
   let s = s * 2;
   ```

---

**Next:** [Module 04 — Operators, control flow, functions](./04-operators-control-flow-functions.md)
