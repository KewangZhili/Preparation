# Module 08 — Strings and Slices

> Goal: master Rust's two string types and the slice abstraction. After this module, `String` vs `&str` stops being mysterious, and the function-signature pattern (`&str` for reads, `String` for owned, `&[T]` for sequence views) becomes second nature.

---

## 1. Two string types

Rust has two string types because strings have two distinct ownership shapes:

- **`String`** — heap-allocated, growable, owned. The owner's job to free.
- **`&str`** — a borrowed view into UTF-8 bytes that live somewhere else.

```rust
let owned: String = String::from("hello");      // 3 words on stack, bytes on heap
let borrowed: &str = &owned;                     // view into owned
let literal: &str = "hello";                     // view into the binary's read-only data
```

You'll see both constantly:
- `String` when a function or struct *holds* string data.
- `&str` when a function just *reads* string data.

### 1.1 The mental picture

`String` internally is three `usize`s on the stack:
```
stack                  heap
┌──────────┐
│ ptr  ────┼──▶ ┌──────────────────────┐
│ len = 5  │    │ h e l l o            │
│ cap = 8  │    └──────────────────────┘
└──────────┘
```

`&str` is a *fat pointer* — two `usize`s on the stack, with no separate heap allocation of its own:
```
stack
┌──────────┐
│ ptr  ────┼──▶ (pointing into someone else's bytes)
│ len = 5  │
└──────────┘
```

A `&str` to a literal points into the executable. A `&str` to a `String` borrows the `String`'s heap bytes.

---

## 2. UTF-8 invariant

A `String` is a `Vec<u8>` constrained to be valid UTF-8. A `&str` is a `&[u8]` with the same constraint. **You cannot have an invalid-UTF-8 string in safe Rust.**

This shapes the API:
- You can iterate **bytes** (`s.bytes()`), **chars** (`s.chars()`), or **char_indices** (`s.char_indices()`).
- You cannot index by byte for character access — `s[0]` doesn't compile, because a `char` may span multiple bytes. Use slicing (which the compiler lets you do but panics if not on a UTF-8 boundary).
- Length — `s.len()` is bytes, **not characters**. For chars, count `s.chars().count()`.

```rust
let s = "héllo";              // h(1) é(2) l(1) l(1) o(1) = 6 bytes
s.len();                      // 6
s.chars().count();            // 5
```

A `char` in Rust is a 4-byte Unicode scalar value. Strings store UTF-8, but iterate as `char`.

### 2.1 Slicing

Slice with byte indices, not character indices. Out-of-bounds or mid-codepoint slicing panics:

```rust
let s = "hello";
&s[0..5];        // "hello"
&s[..2];         // "he"
&s[2..];         // "llo"
// &s[1..2] for "héllo" — would panic if it splits the é
```

In practice, prefer iterator/method APIs over manual slicing:
```rust
s.split(' ')          // iterator over substrings
s.split_whitespace()
s.lines()
s.chars().take(5).collect::<String>()
```

---

## 3. Constructing strings

```rust
let a = String::new();                  // empty
let b = String::from("hello");          // from a literal
let c = String::with_capacity(64);      // pre-sized
let d = "hello".to_string();            // method on str
let e = "hello".to_owned();             // synonym; idiomatic for "I want a String"
let f = format!("x={} y={}", 1, 2);    // formatted
```

`format!` is like `println!` but returns a `String` instead of writing to stdout. Use it for any constructed string.

---

## 4. Common operations

```rust
let mut s = String::from("hello");

// Inspection
s.len();                                // bytes (5)
s.is_empty();                           // false
s.contains("ell");                       // true
s.starts_with("hel");                    // true
s.ends_with("o");                        // true
s.find('l');                             // Some(2) (byte index of first match)

// Mutation (requires `mut`)
s.push('!');                             // append a char
s.push_str(", world");                   // append a str
s.insert(0, '[');
s.insert_str(s.len(), "]");

// Replacement / case
let upper = s.to_uppercase();            // returns new String
let lower = s.to_lowercase();
let replaced = s.replace("hello", "hi"); // returns new String
let trimmed = s.trim();                  // returns &str

// Splitting / joining
let words: Vec<&str> = "a b c".split(' ').collect();
let joined: String = words.join(", ");   // "a, b, c"

// Conversion
let bytes: &[u8] = s.as_bytes();
let v: Vec<u8> = s.into_bytes();         // consumes s
let n: i32 = "42".parse().unwrap();
```

Most string methods return `&str` (when they're slicing into the same buffer) or `String` (when they allocate fresh bytes). Reading the return type tells you whether you need to bind to a `String` or just pass through.

---

## 5. `String` vs `&str` in function signatures

The convention is rigid and easy:

- **Take `&str`** when the function reads but doesn't store:
  ```rust
  fn count_words(s: &str) -> usize { s.split_whitespace().count() }
  ```
  Callers can pass `&String` (auto-coerces to `&str`), `&str`, `&str` literals, slices into other strings — all work.

- **Take `String`** when the function will store or transform:
  ```rust
  fn into_uppercase(s: String) -> String { s.to_uppercase() }
  fn store(name: String) { /* store in a struct */ }
  ```

- **Take `&mut String`** when the function will mutate in place:
  ```rust
  fn append_bang(s: &mut String) { s.push('!'); }
  ```

The deref-coercion `&String -> &str` is automatic. So a `&str` parameter is the most accepting form.

---

## 6. Slices in general — `&[T]`

Slices generalize. A slice is `[T]` (unsized) accessed via `&[T]` or `&mut [T]` (fat pointer: ptr + length).

```rust
let v: Vec<i32> = vec![1, 2, 3, 4, 5];
let s: &[i32] = &v;             // borrow whole vec as a slice
let s: &[i32] = &v[1..4];       // sub-slice
let s: &[i32] = &[1, 2, 3];     // slice of an array literal

fn sum(xs: &[i32]) -> i32 {
    let mut s = 0;
    for x in xs { s += x; }
    s
}

sum(&v);             // pass a Vec as a slice (auto-deref)
sum(&[1, 2, 3]);     // pass an array
sum(&v[..3]);        // pass a sub-range
```

Function APIs almost always take `&[T]`, not `&Vec<T>` — same rule as `&str` for strings. Accepts more callers.

---

## 7. Mutable slices

```rust
fn double_all(xs: &mut [i32]) {
    for x in xs { *x *= 2; }
}

let mut v = vec![1, 2, 3];
double_all(&mut v);
println!("{:?}", v);             // [2, 4, 6]
```

`split_at_mut` lets you get two non-overlapping mutable slices of the same vector:
```rust
let mut v = vec![1, 2, 3, 4];
let (left, right) = v.split_at_mut(2);
// left and right are disjoint &mut [i32] — can mutate independently
```

---

## 8. Arrays vs slices vs Vec

Three closely related types:

| Type | Syntax | Length | Stored | Owns |
|---|---|---|---|---|
| Array | `[T; N]` | compile-time | stack | yes |
| Slice | `[T]` (via `&[T]`) | runtime | borrowed | no |
| Vec | `Vec<T>` | runtime, growable | heap | yes |

Conversions:
```rust
let arr = [1, 2, 3];                    // [i32; 3]
let slice: &[i32] = &arr;               // borrow as slice
let vec: Vec<i32> = arr.to_vec();       // copy into Vec
let vec: Vec<i32> = vec![1, 2, 3];

let back: &[i32] = &vec;                // Vec → slice (auto-deref)
let back: [i32; 3] = vec.try_into().unwrap();  // Vec → array (fallible)
```

Use:
- **Array** when length is known and fixed. `[u8; 32]` for a hash, `[u8; 4]` for an IPv4 address.
- **Vec** for dynamic length / growable.
- **Slice** for parameters and views — almost never store a slice as a field (lifetime issues).

---

## 9. Useful sliced methods

```rust
let v = vec![1, 2, 3, 4, 5];

v.first(); v.last();                    // Option<&T>
v.iter();                                // iterator of &T
v.iter_mut();                            // iterator of &mut T
v.into_iter();                           // iterator of T (consumes v)

v.contains(&3);                          // true
v.iter().position(|&x| x == 3);         // Some(2)

let mut sorted = v.clone();
sorted.sort();
sorted.binary_search(&3);                // Ok(2)

v.windows(3);                            // overlapping &[T] of length 3
v.chunks(2);                             // non-overlapping &[T] of length 2

v.iter().sum::<i32>();
v.iter().product::<i32>();
v.iter().max();
v.iter().min();
```

(Module 15 covers iterators in depth.)

---

## 10. The `Cow<str>` cookie

`Cow<'a, str>` ("Clone-on-Write") holds either an owned `String` or a borrowed `&str`, picked at runtime. Useful when a function might or might not need to allocate:

```rust
use std::borrow::Cow;

fn fix<'a>(s: &'a str) -> Cow<'a, str> {
    if s.contains('@') {
        Cow::Borrowed(s)
    } else {
        Cow::Owned(format!("{}@example.com", s))
    }
}
```

Caller gets a `Cow` they can use as `&str` (via deref). Module 16 returns to it.

---

## 11. Worked example

Splitting a CSV row, normalizing whitespace, returning owned strings:

```rust
fn parse_row(row: &str) -> Vec<String> {
    row.split(',')
       .map(|cell| cell.trim().to_string())
       .collect()
}

let cells = parse_row("  alice  ,30, paris ");
// vec!["alice".to_string(), "30".to_string(), "paris".to_string()]
```

Note:
- `row: &str` — accepts any string-like input.
- `.split(',')` returns an iterator of `&str` (slices into `row`).
- `.trim()` returns `&str`.
- `.to_string()` allocates a new `String` per cell.
- `.collect()` builds the `Vec<String>`.

If you didn't need owned outputs, you could keep the slices:
```rust
fn parse_row<'a>(row: &'a str) -> Vec<&'a str> {
    row.split(',').map(str::trim).collect()
}
```
Zero allocations beyond the `Vec` itself. The lifetime annotation is needed because the output references the input.

---

## 12. Practical rules

- **Function parameter**: prefer `&str` (or `&[T]`) over `&String` (or `&Vec<T>`).
- **Field**: store `String` (or `Vec<T>`) — owns data; struct can move and live independently.
- **Return**: borrow (`&str`) when sliced from input; own (`String`) when constructed.
- **Slicing strings**: at byte indices, on UTF-8 boundaries. Don't blindly index by byte for character work.
- **Comparing**: `==` works on both `String` and `&str`. They interop: `String == &str` and `&str == String` both compile.

---

## 13. Try this

1. Implement `fn first_word(s: &str) -> &str` returning everything up to (excluding) the first space, or the whole string if there's none. Why does the lifetime elision rule cover this?

2. Why does this not compile? What does the compiler tell you?
   ```rust
   fn first(s: &str) -> &str {
       let owned = format!("[{}]", s);
       &owned
   }
   ```

3. Predict and explain:
   ```rust
   let s = String::from("héllo");
   println!("{}", s.len());
   println!("{}", s.chars().count());
   ```

4. Implement `fn capitalize_words(s: &str) -> String` — split on whitespace, capitalize the first character of each word, rejoin with spaces. Use iterators (`split_whitespace`, `chars`, `collect`).

---

**Next:** [Module 09 — Structs, enums, pattern matching](./09-structs-enums-matching.md)
