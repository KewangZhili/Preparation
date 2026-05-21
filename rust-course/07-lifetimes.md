# Module 07 — Lifetimes

> Goal: read and write lifetime annotations. Understand what they mean (a relationship the compiler must verify), when you have to write them (rarely — elision handles most cases), and the patterns that show up in real APIs.

Lifetimes are not a new mechanism — they're how the compiler talks about *borrow durations* it was already tracking. The annotation just gives the compiler enough information to verify cases it can't infer.

---

## 1. What a lifetime is

A **lifetime** is a region of code during which a particular reference is valid. Every reference has one. Often the compiler infers it.

```rust
let r;
{
    let x = 5;
    r = &x;            // r borrows x
}                      // x dropped here
// println!("{}", r);  // ERROR — r outlives x
```

The compiler tracks: `r` was assigned to borrow `x`. `x`'s scope ends at the inner brace. Therefore `r` is invalid past that brace. The use after the block is a compile error.

Lifetimes give us a way to *name* these regions and constrain function signatures with them.

---

## 2. The annotation syntax

```rust
&'a T
&'a mut T
```

The `'a` is a **lifetime parameter** — like a generic type parameter, but for a lifetime. It's introduced in the angle-brackets just like a generic:

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}
```

Reading it: "for some lifetime `'a`, this function takes two `&str` references both alive for `'a`, and returns a `&str` also alive for `'a`."

The lifetime is not chosen by the function. The *caller* picks it implicitly — the compiler infers the smallest `'a` that satisfies all the inputs and the return.

```rust
let s1 = String::from("long string is long");
let r;
{
    let s2 = String::from("short");
    r = longest(&s1, &s2);          // 'a is the intersection of s1 and s2 lifetimes
    println!("{}", r);
}                                   // s2 dropped here
// println!("{}", r);               // ERROR — r might point into s2
```

The compiler picks `'a` = "while s2 is alive, since that's the shorter input lifetime", then refuses any use of `r` after `s2` dies.

---

## 3. Lifetime elision — why you usually don't write `'a`

Most functions don't need explicit lifetimes. Three rules let the compiler insert them automatically:

1. **Each reference parameter gets its own lifetime.** `fn foo(x: &str, y: &str)` becomes `fn foo<'a, 'b>(x: &'a str, y: &'b str)` internally.
2. **If there's exactly one input lifetime, it's assigned to all output references.** `fn foo(x: &str) -> &str` is `fn foo<'a>(x: &'a str) -> &'a str`.
3. **If there's `&self` or `&mut self`, its lifetime is assigned to all output references.** Method case.

So:
```rust
fn first_word(s: &str) -> &str { ... }      // elision applies — no lifetimes needed
fn longest(a: &str, b: &str) -> &str { ... } // elision FAILS — two inputs, ambiguous output
```

The second one needs explicit lifetimes; the compiler can't pick.

In practice, you write lifetimes when:
- You return a reference and have multiple input references (none distinguished by `self`).
- You store references inside a struct.
- You have an unusual shape like "this output borrows from input #1 only".

---

## 4. Lifetimes in structs

A struct holding references must declare the lifetimes:

```rust
struct Excerpt<'a> {
    part: &'a str,
}

let novel = String::from("call me ishmael...");
let first = novel.split('.').next().unwrap();
let e = Excerpt { part: first };
```

`Excerpt<'a>` says: "an Excerpt holds a `&str` that lives at least as long as `'a`. The Excerpt itself can't outlive `'a`."

You'll see this pattern in parsers, iterators, and any data structure that wants to point into existing data without copying.

---

## 5. The `'static` lifetime

`'static` means "lives for the entire program". Two common cases:

- **String literals** are `&'static str`:
  ```rust
  let s: &'static str = "hello";
  ```
  String literals live in the binary's read-only data section; they exist for the program's whole life.

- **Static variables** are `'static`:
  ```rust
  static MAX: i32 = 100;
  let r: &'static i32 = &MAX;
  ```

When a function signature requires `'static`, it usually means "you must give me data that the runtime can hold onto indefinitely". `std::thread::spawn` is the canonical example — the spawned closure may outlive `main`'s scope, so anything it captures must be `'static`.

Beware: `'static` doesn't mean "this reference must point to a literal". Any value held in a `Box` or `Arc` and never dropped can also satisfy `'static`. Conceptually: "as long as needed".

---

## 6. Multiple lifetimes

When two references are independent, give them different lifetimes:

```rust
fn announce<'a, 'b>(text: &'a str, prefix: &'b str) -> &'a str {
    println!("{}", prefix);
    text                    // returned reference borrows from text only
}
```

A constraint between lifetimes:
```rust
fn longest<'a, 'b: 'a>(a: &'a str, b: &'b str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}
```
`'b: 'a` means "`'b` outlives `'a`". So `b` must be alive at least as long as `a`. The function can return either as `&'a str`.

You won't write multi-lifetime functions often. When you do, the compiler errors point you at the shape needed.

---

## 7. Lifetimes in `impl` blocks

A struct with a lifetime parameter needs the lifetime mentioned in `impl`:

```rust
struct Excerpt<'a> {
    part: &'a str,
}

impl<'a> Excerpt<'a> {
    fn part(&self) -> &str {
        self.part
    }
}
```

Method elision rule 3 covers `&self`-based outputs; you rarely need to mention `'a` after declaring it.

---

## 8. Higher-ranked trait bounds (HRTBs)

Sometimes a function needs to work for *any* lifetime. The syntax `for<'a>`:

```rust
fn apply<F>(f: F)
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    let s = String::from("hi");
    f(&s);
}
```

Reads as "F must be a function that, for any lifetime `'a`, takes `&'a str` and returns `&'a str`". Used in iterator and trait-object signatures. You'll meet it in advanced library code; you don't need to write it for most application work.

---

## 9. When lifetimes are hard

Three patterns where the borrow checker pushes back the most:

### 9.1 Storing references in a struct that's also stored

If `Owner` owns `data: Vec<i32>` and `View<'a>` borrows from it, you can't store both in the same struct without self-referential gymnastics:

```rust
struct Bad<'a> {
    data: Vec<i32>,
    view: &'a Vec<i32>,        // wants to point at self.data — not allowed
}
```

Solutions:
- Use indices instead of references (`view: usize` pointing into `data`).
- Hold the data in an `Rc<Vec<i32>>` and clone the `Rc` for the view.
- Use crates like `ouroboros` or `self_cell` for genuine self-references (rare).

### 9.2 Returning a reference from a function whose data is local

```rust
fn make<'a>() -> &'a String {     // ERROR
    let s = String::from("hi");
    &s
}
```

Return owned (`String`) or take the storage as input. References can't survive their data.

### 9.3 Multiple mutable borrows the compiler can't disjoint

Splitting a `Vec`: the compiler refuses two `&mut` into the same `Vec`. Use `split_at_mut`, `iter_mut`, or restructure.

---

## 10. Reading the compiler

The borrow checker now uses **NLL (non-lexical lifetimes)** + **Polonius** machinery. Errors are usually diagnostic with three pieces:
1. Where the borrow occurred.
2. Where the conflicting use is.
3. Where the original is invalidated.

Read all three; the fix is usually in one of those locations (often #2 or #3, not the line the error first points at).

---

## 11. A complete example

A simple parser that returns a reference into the original input:

```rust
struct Token<'a> {
    kind: TokenKind,
    text: &'a str,
}

enum TokenKind { Word, Number }

fn next_token<'a>(input: &'a str) -> Option<(Token<'a>, &'a str)> {
    let trimmed = input.trim_start();
    if trimmed.is_empty() { return None; }

    let end = trimmed.find(|c: char| c.is_whitespace()).unwrap_or(trimmed.len());
    let (head, rest) = trimmed.split_at(end);

    let kind = if head.chars().all(|c| c.is_ascii_digit()) {
        TokenKind::Number
    } else {
        TokenKind::Word
    };

    Some((Token { kind, text: head }, rest))
}
```

`Token<'a>`'s `text` field references the input. The function returns both a `Token<'a>` and a `&'a str` (the remaining input) — both tied to the input's lifetime.

The caller can iterate without ever copying or allocating:
```rust
let mut input = "hello 42 world";
while let Some((tok, rest)) = next_token(input) {
    println!("{:?}", tok.text);
    input = rest;
}
```

---

## 12. Practical advice

- **Don't preemptively annotate.** Let elision do its job. Add lifetimes only when the compiler asks.
- **When stuck, simplify.** If a struct's lifetimes are tangled, ask: do I really need a reference, or could I store an owned value (a `String`, `Vec`, `Box`)?
- **Indices beat references** for graphs and trees. `Vec<Node>` + `usize` indices avoid lifetime headaches entirely.
- **`Rc<T>`/`Arc<T>` shift ownership tracking from compile-time to runtime** — useful when the lifetime structure is genuinely too dynamic to express. Module 16.
- **`'static`** does not mean "magic forever lifetime". Most things are not `'static`. Don't litter your code with it.

---

## 13. Try this

1. Why does this not compile? What's the right signature?
   ```rust
   fn longest(a: &str, b: &str) -> &str {
       if a.len() >= b.len() { a } else { b }
   }
   ```

2. Implement `fn first_word(s: &str) -> &str` returning everything up to (excluding) the first space, or the whole string if there's none. Why does elision suffice here?

3. Define a `struct Pair<'a> { first: &'a str, second: &'a str }`. Write a method `fn longer(&self) -> &str` returning whichever is longer.

4. Why does this not compile? Fix it without adding annotations.
   ```rust
   fn make_excerpt() -> Excerpt<'static> {
       let s = String::from("hi");
       Excerpt { part: &s }
   }
   ```

---

**Next:** [Module 08 — Strings and slices](./08-strings-and-slices.md)
