# Module 06 — Borrowing and References

> Goal: master Rust's references — the way you access a value without taking ownership of it. Understand the aliasing rules (the heart of "fighting the borrow checker"), how non-lexical lifetimes work, and the patterns that emerge when you internalize "shared XOR mutable".

This is the second cornerstone of Rust. Read carefully.

---

## 1. The two reference types

```rust
&T          // shared (immutable) reference — read-only access
&mut T      // mutable reference — read/write, exclusive access
```

A reference is a non-owning pointer. The data still belongs to its original owner; you have a *temporary view* of it.

```rust
let s = String::from("hello");
let r: &String = &s;            // borrow — r references s
println!("{}", r);              // read through r
println!("{}", s);              // s still owns; both work
```

To take a reference, prefix with `&`. To get the value back through a reference, use `*` (deref) — though Rust auto-derefs in most cases:

```rust
let n = 5;
let r = &n;
println!("{}", *r);             // 5 — explicit deref
println!("{}", r);              // 5 — auto-deref via Display

let s = String::from("hi");
let r = &s;
r.len();                        // auto-deref: same as (*r).len()
```

---

## 2. The aliasing rule (the rule)

At any moment, for a given value, you can have **either**:
- any number of `&T` (shared references), **OR**
- exactly one `&mut T` (exclusive reference),

never both.

This is **shared XOR mutable**. It's the central invariant of safe Rust.

```rust
let mut s = String::from("hi");

let r1 = &s;
let r2 = &s;
println!("{} {}", r1, r2);     // OK — many shared refs

let m = &mut s;
m.push_str("!");
println!("{}", m);             // OK — one mutable ref
```

But not at the same time:
```rust
let mut s = String::from("hi");
let r = &s;
let m = &mut s;                // ERROR: cannot borrow `s` as mutable because it is also borrowed as immutable
println!("{} {}", r, m);
```

Why this rule? Two reasons:
- **Iterator invalidation / data races by design.** If a function holds a `&str` into a `String` and another piece of code calls `.push_str()` (which may reallocate), the `&str` would dangle. The compiler's rule prevents this entirely.
- **Reasoning.** When you have `&mut T`, no one else can read or write — pure ownership of mutation lets you reason about a function locally.

---

## 3. Borrowing in functions

The fix to Module 05's awkward code:

```rust
fn print_len(s: &String) {
    println!("len = {}", s.len());
}

let s = String::from("hello");
print_len(&s);                  // pass a borrow
println!("{}", s);              // s still valid

fn append_bang(s: &mut String) {
    s.push_str("!");
}

let mut s = String::from("hi");
append_bang(&mut s);            // pass a mutable borrow
println!("{}", s);              // "hi!"
```

The signature tells you exactly what the function will do:
- `&T` — "I'll read; I won't own; you can pass me your value safely."
- `&mut T` — "I'll modify; I won't own; you must give me exclusive temporary access."
- `T` — "I'll take ownership; you can't use it after."

Reading function signatures is most of how you read Rust. Internalize these forms.

---

## 4. Non-lexical lifetimes (NLL)

Older Rust treated borrow scope as the **lexical** scope of the binding (until the closing brace). Modern Rust (since 2018) uses **non-lexical lifetimes**: a borrow lasts only until its **last use**, not until the end of the block.

```rust
let mut s = String::from("hi");

let r = &s;
println!("{}", r);              // last use of r

let m = &mut s;                 // OK — r is no longer "live"
m.push_str("!");
```

Without NLL, that wouldn't compile. With NLL, it does. This makes a *lot* of code "just work" — you almost never need to introduce extra `{}` blocks to end a borrow.

The compiler computes the smallest region of code that needs each reference to be valid. Two refs conflict only if their live regions overlap.

---

## 5. Mutable references — common patterns

### 5.1 In-place mutation

```rust
fn double_all(xs: &mut Vec<i32>) {
    for x in xs.iter_mut() {
        *x *= 2;
    }
}

let mut v = vec![1, 2, 3];
double_all(&mut v);
println!("{:?}", v);            // [2, 4, 6]
```

### 5.2 Multiple parameters — split borrows

You can have multiple `&mut` references *into different parts* of a struct simultaneously, as long as the compiler can see they're disjoint:

```rust
struct Pair { a: i32, b: i32 }
let mut p = Pair { a: 1, b: 2 };
let ra = &mut p.a;
let rb = &mut p.b;
*ra += 10;
*rb += 20;
// fine — the compiler proves a and b are disjoint
```

For a `Vec`, you'd use `split_at_mut`:
```rust
let mut v = vec![1, 2, 3, 4];
let (left, right) = v.split_at_mut(2);
left[0] = 10;
right[0] = 20;
// v is now [10, 2, 20, 4]
```

### 5.3 Reborrowing

When you pass `&mut T` to a function, you don't move the borrow — you *reborrow*. The compiler inserts a temporary inner borrow; when the call returns, your original borrow is live again.

```rust
fn modify(x: &mut i32) { *x += 1; }
let mut n = 5;
let r = &mut n;
modify(r);                       // reborrows; r still usable after
modify(r);                       // again
println!("{}", n);               // 7  (after r's last use)
```

You'll occasionally need to write `&mut *r` to make a reborrow explicit. Mostly the compiler handles it.

---

## 6. Dangling references — impossible in safe Rust

The compiler refuses references that would outlive their referent:

```rust
fn dangle() -> &String {        // ERROR: missing lifetime specifier
    let s = String::from("hi");
    &s
}                               // s dropped here — & would dangle
```

Functions that return references must have **lifetimes** describing what they reference (Module 07). The borrow checker proves the returned reference is valid for its declared lifetime.

If you really need to return owned data, return `String` instead of `&String`. References are for borrowing data that lives somewhere else.

---

## 7. Method receivers: `&self`, `&mut self`, `self`

Methods (Module 09) have one of three receivers:
- `&self` — borrow the instance (read-only). Most common.
- `&mut self` — borrow mutably.
- `self` — take ownership (consumes the instance).

```rust
impl String {
    pub fn len(&self) -> usize { ... }                // read-only
    pub fn push_str(&mut self, s: &str) { ... }       // mutating
    pub fn into_bytes(self) -> Vec<u8> { ... }        // consuming
}

let mut s = String::from("hi");
s.len();                                              // &s
s.push_str("!");                                      // &mut s
let bytes = s.into_bytes();                           // s consumed
// s is gone
```

Reading these on a method shows you exactly what the call does.

---

## 8. References and the call site

When you call `print_len(&s)`, you're explicitly creating a reference. When you call `s.len()`, the `&self` receiver is auto-borrowed — Rust inserts the `&` for you.

```rust
let s = String::from("hi");
s.len();                        // shorthand for (&s).len()
```

This auto-ref-deref makes method syntax painless. Function-pointer-style call requires explicit `&`:
```rust
let f = String::len;
f(&s);
```

---

## 9. References to references; smart pointers

A reference is itself a value, so:
```rust
let s = String::from("hi");
let r: &String = &s;
let rr: &&String = &r;
```

Rare in practice; the compiler auto-derefs through chains.

Beyond plain `&T`/`&mut T`, "smart pointers" — `Box<T>`, `Rc<T>`, `Arc<T>`, `RefCell<T>` — are owned values that *act like* references via the `Deref` trait. Module 16. For now, treat every fancy pointer as "a reference-like thing with extra ownership rules".

---

## 10. Slices: `&[T]` and `&str`

A **slice** is a reference to a contiguous sequence inside a larger collection. Slices have type `&[T]` (or `&mut [T]`) and `&str` for strings.

```rust
let v = vec![1, 2, 3, 4, 5];
let s: &[i32] = &v[1..4];        // borrow of elements 1, 2, 3
println!("{:?}", s);              // [2, 3, 4]

let text = String::from("hello world");
let hello: &str = &text[..5];     // first 5 bytes (must be valid UTF-8 boundary)
```

Slice references contain *two* words: pointer + length. They're called "fat pointers".

The conventional way to take "a sequence of ints" as a parameter is `&[i32]`, not `&Vec<i32>`. A `&[i32]` accepts arrays, vec, sub-slices uniformly:

```rust
fn sum(xs: &[i32]) -> i32 { xs.iter().sum() }

sum(&[1, 2, 3]);
sum(&vec![1, 2, 3]);
sum(&v[1..4]);
```

Module 08 dives into strings and slices.

---

## 11. Common patterns and frustrations

### 11.1 "Cannot borrow `x` as mutable, as it is behind a `&` reference"

```rust
fn print_len(s: &String) {
    s.push_str("!");                // ERROR — s is &String, immutable
}
```

The receiver is `&String`, not `&mut String`. Take `&mut String` if mutation is intended.

### 11.2 "Closure may outlive the function" — capture rules

A closure that borrows is bound to the lifetime of what it borrows:
```rust
fn make() -> impl Fn() -> i32 {
    let x = 5;
    || x         // ERROR? (actually fine — x is i32, Copy, so captured by copy)
}

fn make() -> impl Fn() -> &str {
    let s = String::from("hi");
    || &s        // ERROR — `s` doesn't live long enough; closure outlives s
}
```

Fix: move ownership in (`move ||`) or return owned data.

### 11.3 Iterating a Vec while mutating it

```rust
let mut v = vec![1, 2, 3];
for x in &v {
    if *x > 1 { v.push(*x); }   // ERROR — &v conflicts with v.push (&mut v)
}
```

The compiler refuses iterator invalidation. Restructure: collect changes first, apply after:
```rust
let mut v = vec![1, 2, 3];
let extras: Vec<i32> = v.iter().filter(|&&x| x > 1).copied().collect();
v.extend(extras);
```

### 11.4 `Vec` reallocation invalidating refs

```rust
let mut v: Vec<i32> = Vec::with_capacity(2);
v.push(1);
let r = &v[0];                // borrow into v
v.push(2);                    // ERROR — would invalidate r if reallocation occurred
println!("{}", r);
```

Even though `v.push(2)` *might* not reallocate, the compiler conservatively treats `&mut Vec` and `&Vec` as conflicting.

---

## 12. The pattern: design APIs around borrows

Functions almost always take borrows, not owned values:

```rust
fn count_words(text: &str) -> usize { ... }
fn sort_in_place(xs: &mut [i32]) { ... }
fn make_user(name: &str, email: &str) -> User { ... }
```

Take ownership only when you'll **store** the value, transform it and return a new owned value, or consume it:

```rust
fn create_owned(name: String) -> User { User { name, ... } }
fn into_uppercase(s: String) -> String { s.to_uppercase() }
```

Methods follow the same rule. `&self` for read-only, `&mut self` for mutation, `self` for consuming.

---

## 13. A small worked example

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let s1 = String::from("hello world");
    let s2 = String::from("hi");
    let result = longest(&s1, &s2);
    println!("{}", result);
}
```

That `'a` is a lifetime parameter — saying "the result references whichever input is alive". Module 07 explains it. For now, note that `longest` *borrows* and *returns a borrow* — no allocation, no copy.

---

## 14. Try this

1. Why does this fail? Fix three ways: clone the input, change the parameter type, change the order of operations.
   ```rust
   fn first_word(s: &String) -> &str {
       &s[..s.find(' ').unwrap_or(s.len())]
   }
   let s = String::from("hello world");
   let w = first_word(&s);
   // s.clear();
   println!("{}", w);
   ```

2. Why does the compiler reject this? Use NLL principles to predict.
   ```rust
   let mut v = vec![1, 2, 3];
   let r = &v[0];
   v.push(4);
   println!("{}", r);
   ```

3. Convert this to use slices instead of `Vec`s where possible:
   ```rust
   fn sum(xs: &Vec<i32>) -> i32 { xs.iter().sum() }
   ```

4. Why is `&mut self` exclusive? Construct an example showing what would go wrong without the rule.

---

**Next:** [Module 07 — Lifetimes](./07-lifetimes.md)
