# Module 05 — Ownership

> Goal: deeply understand Rust's central novelty. Ownership is what lets Rust have no garbage collector and no memory bugs. Most "fighting the borrow checker" frustration is really "fighting the ownership rules". After this module those rules become natural.

This is the most important module in the course. Read it twice if needed.

---

## 1. The three rules

The rules are short:

1. **Each value has a single *owner*.**
2. **There can be only one owner at a time.**
3. **When the owner goes out of scope, the value is dropped (destroyed).**

The compiler enforces these statically. Memory safety falls out as a consequence.

---

## 2. The motivating problem

Consider a string in C++:
```cpp
std::string s = "hello";
std::string t = s;       // copies the bytes — both own their own copy
```

That's a deep copy on assignment. Cheap for `int`, expensive for big buffers.

In a language with GC like Java:
```java
String s = "hello";
String t = s;            // same object, two references; GC will free when both unused
```

Only references move; data isn't copied; GC cleans up later.

Rust threads a third needle. Assignment **moves** ownership:
```rust
let s = String::from("hello");
let t = s;               // ownership moves from s to t
println!("{}", s);       // ERROR: borrow of moved value: `s`
println!("{}", t);       // OK
```

After the `let t = s;`, `s` is invalidated. The data on the heap is *not* copied. There's no GC. Yet there's no double-free at the end of scope, because only `t` (the new owner) gets dropped.

This is the **move**. It's the fundamental operation in Rust.

---

## 3. Stack vs heap, again

Where a value lives matters because *what gets moved* is shaped by it.

- **Stack** (cheap, fixed-size, freed on scope exit): primitives (`i32`, `f64`, `bool`, `char`), fixed-size arrays of those, tuples and structs of stack-only fields.
- **Heap** (allocated, can grow, freed when owner is dropped): `String`, `Vec<T>`, `Box<T>`, anything dynamically sized.

A `String` value is actually three `usize`s on the stack: pointer-to-bytes, length, capacity. Those three words point to a heap allocation containing the actual UTF-8 bytes:

```
stack                     heap
┌─────────────┐
│ ptr ────────┼──────▶ ┌──────────────────────┐
│ len = 5     │        │ h e l l o            │
│ cap = 8     │        └──────────────────────┘
└─────────────┘
```

When you "move" a `String`, only the three stack words are copied to the new owner. The heap allocation is unchanged — but now `t` points to it and `s` is invalidated.

---

## 4. `Copy` types — exempt from move

Some types are so cheap to copy (a few bytes, fully on the stack) that Rust just *copies* them on assignment instead of moving:

```rust
let x = 5;
let y = x;
println!("{} {}", x, y);    // OK — both 5
```

`i32` is `Copy`. So is every numeric primitive, `bool`, `char`, fixed-size arrays of `Copy` elements, and tuples whose components are all `Copy`.

A type is `Copy` if and only if it implements the `Copy` trait. The compiler determines this:
- **All built-in primitives are `Copy`.**
- **Anything that owns heap data (`String`, `Vec`, `Box`) is NOT `Copy`** — copying would mean two owners of the same allocation, breaking the rules.
- **References (`&T`, `&mut T`) follow special rules** — `&T` is `Copy`, `&mut T` is not.

You can opt your own type into `Copy` if all its fields are `Copy`:
```rust
#[derive(Copy, Clone)]
struct Point { x: i32, y: i32 }
```

Most types you write won't be `Copy`. `Copy` is for "tiny value types"; everything else moves.

---

## 5. Function calls move (or copy)

Passing to a function is the same as `let` assignment — it moves (for non-Copy) or copies (for Copy):

```rust
fn takes_string(s: String) {
    println!("{}", s);
}                                 // s dropped here

fn main() {
    let s = String::from("hi");
    takes_string(s);              // ownership moves into the function
    // println!("{}", s);         // ERROR — s was moved
}
```

For `Copy` types:
```rust
fn takes_int(n: i32) { ... }

let x = 5;
takes_int(x);                     // x is COPIED
println!("{}", x);                // OK — x still valid
```

### 5.1 Returning moves ownership back out

```rust
fn passthrough(s: String) -> String {
    s         // returns ownership
}

let s = String::from("hi");
let t = passthrough(s);
// s is gone; t now owns the data
```

This is the awkward phase of learning Rust. Functions that take and return ownership force a particular structure. **Borrowing** (Module 06) is the way out — it's what you'll usually want.

---

## 6. `Drop` — the destructor

When an owner goes out of scope, Rust calls the value's destructor. For built-in types like `String`, the destructor frees the heap allocation. For your own types, you can implement `Drop`:

```rust
struct Resource { name: String }

impl Drop for Resource {
    fn drop(&mut self) {
        println!("dropping {}", self.name);
    }
}

fn main() {
    let r = Resource { name: String::from("file") };
    println!("done");
}
// prints:
//   done
//   dropping file
```

Drop order is: variables drop in **reverse order of declaration** within a scope. Fields drop in **declaration order** within their owner. So a struct's first field drops first.

You don't normally implement `Drop`. The standard library does it for things that own resources (files, sockets, locks, allocations). When you do — for example, releasing a custom resource — the pattern is RAII: acquire in the constructor, release in `Drop`. Same as C++ destructors, statically tracked.

You can't call `Drop::drop()` directly. Use `std::mem::drop(value)` to drop early:
```rust
let s = String::from("hi");
drop(s);          // freed now, before end of scope
// println!("{}", s);  // error — moved
```

---

## 7. Cloning — explicit deep copy

To get a true copy of a non-`Copy` value, call `.clone()`:

```rust
let s = String::from("hello");
let t = s.clone();           // deep copy — new heap allocation
println!("{} {}", s, t);     // both work
```

`.clone()` is intentionally explicit — it might be expensive. The convention:
- **Primitives**: implicit copy on `=` (no `.clone()` needed).
- **Cheap-to-copy types**: implement `Copy` so they auto-copy.
- **Anything else**: explicit `.clone()` if you really want a duplicate.

Cloning is sometimes the right answer (when you genuinely need two owned copies). Often it's the wrong answer (you wanted a borrow, not a copy). The compiler errors will steer you.

---

## 8. Ownership in compound types

A struct or enum *owns* its fields. Moving the struct moves all its fields:

```rust
struct Person {
    name: String,
    age: u32,
}

let p = Person { name: String::from("Alice"), age: 30 };
let q = p;
// println!("{}", p.name);     // ERROR — p was moved
println!("{}", q.name);        // OK
```

You can also move *out* of a struct field:
```rust
let p = Person { name: String::from("Alice"), age: 30 };
let n = p.name;            // p.name moved out
// println!("{}", p.name); // ERROR
println!("{}", p.age);     // OK — age is u32 (Copy), still there
// println!("{:?}", p);    // ERROR if we tried to use p as a whole
```

This is called **partial move**. The struct as a whole is no longer usable, but Copy fields remain accessible by themselves.

A `Vec<T>` or `String` owns its heap buffer. Moving the `Vec` moves the buffer (i.e., transfers ownership of the buffer pointer).

---

## 9. Closures capture by ownership too

A closure that uses a variable captures it. By default, the capture mode is the **least restrictive** that works — borrow if possible, move otherwise:

```rust
let s = String::from("hi");
let print_it = || println!("{}", s);    // captures &s — borrow
print_it();
println!("{}", s);                       // s still valid

let s = String::from("hi");
let consume = move || { let _: String = s; };  // `move` forces ownership
// println!("{}", s);                    // ERROR — moved into closure
```

The `move` keyword on a closure forces it to take ownership of every variable it uses. Common with thread spawning (Module 18).

Module 15 covers closures in depth.

---

## 10. The mental picture you should now have

When you read Rust, every value has a single owner at every moment. Operations are:
- **Move**: the owner changes (the value is the same; the variable name changes). Old owner is invalidated.
- **Copy** (only for `Copy` types): both variables now hold the same bytes; both remain valid.
- **Borrow**: a temporary, non-owning reference is created. Owner doesn't change. (Module 06.)
- **Drop**: the owner goes out of scope, destructor runs, memory freed.

Programs that satisfy these rules are compiled. Programs that don't are rejected, with messages like:
```
error[E0382]: borrow of moved value: `s`
  --> src/main.rs:4:20
   |
2  |     let s = String::from("hello");
   |         - move occurs because `s` has type `String`, which does not implement the `Copy` trait
3  |     let t = s;
   |             - value moved here
4  |     println!("{}", s);
   |                    ^ value borrowed here after move
```

The compiler tells you where the move happened and where the (no longer valid) use occurred. Treat these errors as "you tried to use a value after giving it away".

---

## 11. Idioms to move forward

Three patterns that come up constantly:

### 11.1 Take-and-return when you must own it

```rust
fn add_world(mut s: String) -> String {
    s.push_str(" world");
    s
}

let s = String::from("hello");
let s = add_world(s);
```

Used when the function genuinely needs ownership (to store in a long-lived structure, return it, modify and return it).

### 11.2 Borrow when you don't need ownership

```rust
fn print_len(s: &String) {                  // borrow — s is just visited
    println!("{}", s.len());
}
let s = String::from("hi");
print_len(&s);                               // pass a reference
println!("{}", s);                           // s still valid
```

Module 06 covers references; the takeaway: **prefer borrowing**. Take ownership only when you must.

### 11.3 Clone for true duplication

```rust
let s = String::from("hi");
let t = s.clone();
process_a(s);
process_b(t);
```

Used when both consumers want their own copy. Avoid using `.clone()` to "shut up the borrow checker" — usually the right fix is borrowing or restructuring.

---

## 12. Worked example — and the next problem

```rust
fn longest(a: String, b: String) -> String {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let s1 = String::from("hello");
    let s2 = String::from("hi");
    let result = longest(s1, s2);    // both s1 and s2 moved in
    println!("{}", result);
    // println!("{} {}", s1, s2);    // ERROR — both moved
}
```

This works but is awkward. The function consumed the inputs to look at them, when really it just needed to read them. The borrow checker is pushing us toward references — Module 06 next.

---

## 13. Try this

1. Why does this not compile? Fix it three ways: clone, return, borrow (skip ahead — try a `&String` parameter).
   ```rust
   fn takes(s: String) { println!("{}", s); }
   let s = String::from("hi");
   takes(s);
   takes(s);
   ```

2. Predict whether each compiles:
   ```rust
   let x = 5;
   let y = x;
   println!("{} {}", x, y);
   ```
   ```rust
   let x = String::from("hi");
   let y = x;
   println!("{} {}", x, y);
   ```
   What's the difference? (Copy vs move.)

3. Make this struct `Copy`. Why does adding `String` break it?
   ```rust
   #[derive(Copy, Clone)]
   struct Vec2 { x: f64, y: f64 }
   ```

4. What's printed?
   ```rust
   struct R(String);
   impl Drop for R {
       fn drop(&mut self) { println!("drop {}", self.0); }
   }
   fn main() {
       let a = R(String::from("a"));
       let b = R(String::from("b"));
       println!("end of main");
   }
   ```

---

**Next:** [Module 06 — Borrowing and references](./06-borrowing-references.md)
