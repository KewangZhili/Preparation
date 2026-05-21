# Module 15 — Closures and Iterators

> Goal: write idiomatic Rust. Closures and iterators are how you express loops, transformations, and filters in real Rust code. Understand the closure traits (`Fn`, `FnMut`, `FnOnce`), iterator laziness, and the standard combinators.

These are the tools that make Rust feel functional without giving up performance.

---

## 1. Closures — anonymous functions

```rust
let add = |a, b| a + b;
let result = add(2, 3);                 // 5
```

Syntax: `|params| expression` or `|params| { block }`. Types are usually inferred but can be annotated:

```rust
let add = |a: i32, b: i32| -> i32 { a + b };
```

Closures can **capture** variables from the enclosing scope:

```rust
let n = 10;
let add_n = |x| x + n;            // captures n by reference
add_n(5);                          // 15
```

Capture mode is chosen automatically — by reference if possible, by mutable reference if needed, by move if forced.

---

## 2. The three closure traits — `Fn`, `FnMut`, `FnOnce`

Closures are values implementing one (or more) of these traits, depending on what they do with captured variables.

| Trait | What the closure does | Can call |
|---|---|---|
| `FnOnce(Args) -> R` | consumes captured state | once |
| `FnMut(Args) -> R`  | mutates captured state | multiple times |
| `Fn(Args) -> R`     | only reads captured state | multiple times, immutably |

Hierarchy: every `Fn` is also `FnMut` (you can mutate via `&mut Self`, just don't), and every `FnMut` is also `FnOnce`. So `Fn ⊆ FnMut ⊆ FnOnce`.

```rust
let s = String::from("hi");
let print = || println!("{}", s);          // captures &s — Fn (and FnMut, FnOnce)

let mut v = Vec::new();
let push = |x: i32| v.push(x);              // captures &mut v — FnMut

let owned = String::from("hi");
let consume = move || { let _: String = owned; };   // moves owned — FnOnce
```

When you write a function that takes a closure, you choose the most permissive bound:
- Use `Fn` if you'll call it many times and don't need it to mutate.
- Use `FnMut` if it'll mutate.
- Use `FnOnce` if you'll call it at most once.

```rust
fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 { f(x) }
fn for_each<F: FnMut(i32)>(mut f: F, xs: &[i32]) { for &x in xs { f(x) } }
fn run_once<F: FnOnce() -> String>(f: F) -> String { f() }
```

The compiler infers which trait your closure implements based on what it captures and how.

### 2.1 The `move` keyword

`move` forces the closure to take ownership of every captured variable:

```rust
let s = String::from("hi");
let f = move || println!("{}", s);
// println!("{}", s);     // ERROR — s was moved into the closure
f();
```

Use `move` when:
- The closure will outlive the current scope (e.g. spawned on a thread).
- You want to make capture explicit.

`std::thread::spawn` requires `move` because the closure may run after the spawning frame returns.

---

## 3. Closures vs functions

A `fn` is a function pointer — no captured state. A closure carries state. In type signatures:

```rust
fn add(a: i32, b: i32) -> i32 { a + b }

let f: fn(i32, i32) -> i32 = add;          // function pointer
let g = |a: i32, b: i32| a + b;             // closure (no captures, but unique opaque type)
```

A closure that doesn't capture anything **can** coerce to a `fn` pointer:
```rust
let h: fn(i32) -> i32 = |x| x + 1;
```

When a closure captures, it gets a unique anonymous type the compiler generates. To pass it around, use a generic bound (`F: Fn(...) -> ...`), `impl Fn(...)`, or a trait object (`Box<dyn Fn(...)>`).

---

## 4. Iterators — the `Iterator` trait

The most-used trait in Rust:

```rust
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    // 60+ default methods
}
```

Anything that produces a sequence of values one-at-a-time is an iterator. `next()` returns `Some(item)` or `None` to signal end.

How a `for` loop desugars:
```rust
for x in xs { ... }

// roughly:
let mut iter = xs.into_iter();
while let Some(x) = iter.next() {
    ...
}
```

### 4.1 Three ways to iterate a collection

Every collection has three:

```rust
let v = vec![1, 2, 3];

for x in &v        { /* x: &i32  — borrow */ }
for x in &mut v    { /* x: &mut i32 */ }   // (would need mut v)
for x in v         { /* x: i32   — consume */ }
```

`v.iter()`, `v.iter_mut()`, `v.into_iter()` are the explicit methods. The desugared form of `for x in c` calls `c.into_iter()`.

For a `Vec<T>`, `into_iter` consumes the vec and yields `T`s; `iter` borrows and yields `&T`. Same convention everywhere.

---

## 5. The combinators — adapters and consumers

Iterators have two kinds of methods:

- **Adapters** — return a new iterator (lazy). `map`, `filter`, `take`, `skip`, `zip`, `enumerate`, `chain`, `flat_map`, `inspect`, ...
- **Consumers** — consume the iterator and produce a value. `collect`, `sum`, `count`, `fold`, `reduce`, `find`, `any`, `all`, `min`, `max`, `for_each`, ...

A pipeline is a series of adapters terminated by a consumer:

```rust
let total: i32 = vec![1, 2, 3, 4, 5]
    .iter()
    .filter(|&&x| x % 2 == 0)        // 2, 4
    .map(|&x| x * x)                  // 4, 16
    .sum();                           // 20
```

Nothing happens until the consumer (`sum`) pulls. Adapters are lazy.

### 5.1 `map`

```rust
v.iter().map(|x| x * 2)
```

Transform each element. `map(|x| ... )` produces an iterator of new items.

### 5.2 `filter`

```rust
v.iter().filter(|&&x| x > 0)
```

Keep elements matching a predicate. Note `&&x` — `filter` passes `&Item`, and `Item` here is `&i32`, so the closure receives `&&i32`.

### 5.3 `flat_map`

```rust
let words = vec!["hello world", "foo bar"];
let all: Vec<&str> = words.iter().flat_map(|s| s.split(' ')).collect();
// ["hello", "world", "foo", "bar"]
```

Like map, but each element produces an iterator; the results concatenate.

### 5.4 `fold` / `reduce`

```rust
let sum: i32 = (1..=5).fold(0, |acc, x| acc + x);     // 15
let max = vec![3, 1, 4].into_iter().reduce(|a, b| a.max(b));   // Some(4)
```

`fold` takes an initial accumulator; `reduce` uses the first element as the initial.

### 5.5 `collect`

Build a collection from an iterator. Polymorphic — annotate or use turbofish:

```rust
let v: Vec<i32>           = (1..=5).collect();
let s: HashSet<i32>       = (1..=5).collect();
let m: HashMap<&str, i32> = vec![("a", 1), ("b", 2)].into_iter().collect();
let s: String              = vec!['a', 'b', 'c'].into_iter().collect();

let v = (1..=5).collect::<Vec<_>>();      // turbofish form
```

`collect::<Result<Vec<_>, _>>()` — collecting an iterator of `Result`s into a `Result` of `Vec`. Stops on the first `Err`. Common pattern:

```rust
let parsed: Result<Vec<i32>, _> =
    vec!["1", "2", "3"].iter().map(|s| s.parse::<i32>()).collect();
```

### 5.6 More adapters

```rust
.take(n)             // first n
.skip(n)             // skip first n
.take_while(p)       // until p fails
.skip_while(p)       // until p succeeds
.enumerate()         // (index, item)
.zip(other)          // pair items from two iterators
.chain(other)        // concatenate
.rev()               // reverse (requires DoubleEndedIterator)
.cycle()             // infinite repeat
.peekable()          // can peek without consuming
.step_by(n)          // every nth
.windows(n)          // overlapping &[T]   (slice method, not iterator method)
.chunks(n)           // non-overlapping &[T]
.cloned()             // &T -> T (requires T: Clone)
.copied()             // &T -> T (requires T: Copy)
```

### 5.7 Consumers

```rust
.count()                  // usize
.sum::<i32>()
.product::<i64>()
.min()  .max()           // Option<T>
.any(|x| pred(x))         // bool
.all(|x| pred(x))         // bool
.find(|x| pred(x))         // Option<T>
.position(|x| pred(x))     // Option<usize>
.for_each(|x| f(x));     // side effects
.last();                  // Option<T>
.nth(i);                  // Option<T>
```

---

## 6. Method-chain idioms

Common patterns:

```rust
// Counting / summing
let n = words.iter().filter(|w| w.len() > 3).count();

// Grouping by predicate (partition)
let (evens, odds): (Vec<i32>, Vec<i32>) = nums.iter().partition(|&&x| x % 2 == 0);

// Joining strings
let joined: String = words.iter().enumerate()
    .map(|(i, w)| format!("{}={}", i, w))
    .collect::<Vec<_>>()
    .join(",");

// Build a HashMap of counts
let counts: HashMap<&str, usize> = words.iter().fold(HashMap::new(), |mut m, w| {
    *m.entry(*w).or_insert(0) += 1;
    m
});

// Convert each then unwrap-or-default
let nums: Vec<i32> = strs.iter().filter_map(|s| s.parse().ok()).collect();
```

`filter_map` (filter + map in one) is great for "convert and skip on failure": `|s| s.parse().ok()` returns `Option<i32>`; `filter_map` keeps only the `Some`s.

---

## 7. Implementing your own iterator

Implement `next`; get all 60+ default methods.

```rust
struct Counter { current: u32, end: u32 }

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<u32> {
        if self.current < self.end {
            let v = self.current;
            self.current += 1;
            Some(v)
        } else {
            None
        }
    }
}

let total: u32 = Counter { current: 0, end: 5 }.sum();   // 0+1+2+3+4 = 10
```

Useful when you want to expose your own data structure as a sequence — parsers, custom containers, lazy generators.

---

## 8. Iteration laziness — what compiles to what

A pipeline like:
```rust
v.iter().filter(...).map(...).sum::<i32>()
```

…compiles down (with optimizations) to roughly the same code as:
```rust
let mut s = 0;
for x in &v {
    if pred(x) { s += transform(x); }
}
s
```

The compiler inlines the closures, fuses the adapters, and the result is a tight loop. **Iterator chains are not slower than hand-written loops** — they're often faster because the compiler can apply more optimizations through the more declarative form.

This is what "zero-cost abstraction" means in practice.

---

## 9. Iterator vs `for` loop — when to pick which

**Iterator chains**:
- Reading "transform then collect": `xs.iter().filter(...).map(...).collect()`.
- Sums, products, max, count.
- Pipeline-shaped logic.

**`for` loop**:
- Multi-step bodies that don't fit a single closure.
- Mutable state across iterations that's hard to express with `fold`.
- Iteration with early `break` based on multiple conditions.

Modern Rust often uses both: `for` loops calling iterator-chain helpers internally.

---

## 10. Common gotchas

### 10.1 Reference inside closure

```rust
v.iter().filter(|x| *x > 0)            // x: &&i32 if iter is over &i32
v.iter().filter(|&x| x > 0)            // pattern-destructure to &i32
v.iter().filter(|&&x| x > 0)           // destructure both refs to i32
```

The number of `&`s in the pattern matches what the closure receives.

### 10.2 `iter()` vs `into_iter()` on `Vec`

- `v.iter()` borrows; yields `&T`. Most common.
- `v.into_iter()` consumes; yields `T`. Use when you want to pull out owned values.

### 10.3 Borrow checker + closures

```rust
let mut v = vec![1, 2, 3];
let push = |x: i32| v.push(x);
v.push(0);              // ERROR — push closure borrows v mutably
push(4);
```

Closures hold their captures for as long as they're alive.

### 10.4 Returning closures

A closure has an anonymous type. To return one:

```rust
fn make_adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n
}
```

`impl Fn(i32) -> i32` says "some opaque type implementing this trait". For trait objects (heterogeneous list of closures), use `Box<dyn Fn(i32) -> i32>`.

---

## 11. A worked example — top-K frequent words

```rust
use std::collections::HashMap;

fn top_k_words(text: &str, k: usize) -> Vec<(String, usize)> {
    let mut counts: HashMap<String, usize> = HashMap::new();
    for w in text.split_whitespace() {
        *counts.entry(w.to_lowercase()).or_insert(0) += 1;
    }

    let mut pairs: Vec<(String, usize)> = counts.into_iter().collect();
    pairs.sort_by(|a, b| b.1.cmp(&a.1).then_with(|| a.0.cmp(&b.0)));
    pairs.into_iter().take(k).collect()
}

fn main() {
    let text = "the quick brown fox jumps over the lazy dog the";
    println!("{:?}", top_k_words(text, 3));
    // [("the", 3), ("brown", 1), ("dog", 1)]
}
```

Notice the chains: `into_iter().collect()` to convert the HashMap into a Vec; `into_iter().take(k).collect()` to keep only the top K.

---

## 12. Try this

1. Convert this loop to an iterator chain:
   ```rust
   let mut out = Vec::new();
   for s in input {
       let t = s.trim();
       if !t.is_empty() { out.push(t.to_uppercase()); }
   }
   ```
2. Implement `fn average(xs: &[f64]) -> Option<f64>` — `None` if empty. Use `iter` + `sum` + `len` (as `f64`).
3. Why does this not compile? Fix it.
   ```rust
   let v = vec![1, 2, 3];
   let n = v.iter().sum();
   println!("{}", n);
   ```
4. Implement an iterator for the Fibonacci sequence. Consume the first 10 with `take(10).collect::<Vec<_>>()`.

---

**Next:** [Module 16 — Smart pointers and interior mutability](./16-smart-pointers.md)
