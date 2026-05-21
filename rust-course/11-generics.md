# Module 11 — Generics

> Goal: read and write generic code — generic functions, structs, enums, methods. Understand what *monomorphization* means at compile time. Module 12 (traits) is the natural follow-up; this module focuses on the syntax and the no-bounds patterns first.

---

## 1. Why generics

Without them, you'd write a `largest_i32`, `largest_f64`, `largest_string`, ... duplicating the loop.

With them:
```rust
fn largest<T: PartialOrd>(xs: &[T]) -> &T {
    let mut best = &xs[0];
    for x in xs {
        if x > best { best = x; }
    }
    best
}

largest(&[1, 5, 3]);
largest(&[1.5, 2.5, 0.5]);
largest(&["hello", "hi", "world"]);
```

One implementation, many element types.

---

## 2. Generic functions

```rust
fn first<T>(xs: &[T]) -> Option<&T> {
    xs.first()
}
```

The `<T>` after the name **introduces** a type parameter. Inside the function, `T` is a placeholder for whatever type the caller picks. The compiler infers `T` from the arguments.

You can have multiple type parameters:
```rust
fn pair<A, B>(a: A, b: B) -> (A, B) { (a, b) }
```

### 2.1 Bounds (preview — Module 12 in depth)

By default, you can do almost nothing with a `T` because it could be any type. To do *anything* — compare, print, copy — you need a **trait bound**:

```rust
fn print_first<T: std::fmt::Debug>(xs: &[T]) {
    if let Some(first) = xs.first() {
        println!("{:?}", first);
    }
}
```

`T: Debug` means "T must implement the `Debug` trait". Now `{:?}` works. Without the bound, the compiler refuses.

The `where` clause is an alternative for cleaner long bounds:
```rust
fn process<T, U>(t: T, u: U)
where
    T: std::fmt::Debug + Clone,
    U: std::iter::IntoIterator,
{
    ...
}
```

Module 12 covers traits and bounds in depth. For now, recognize the syntax `<T: Bound>` or `where T: Bound`.

---

## 3. Generic structs

```rust
struct Pair<A, B> {
    first: A,
    second: B,
}

let p = Pair { first: 1, second: "hi" };       // Pair<i32, &str>
let q = Pair::<f64, bool> { first: 1.0, second: true };
```

The compiler usually infers; the explicit `Pair::<f64, bool>` (turbofish) is occasionally needed.

`Option<T>` and `Vec<T>` are the canonical examples:
```rust
enum Option<T> {
    Some(T),
    None,
}

struct Vec<T> { ... }
```

When you write `Vec<i32>`, the compiler uses the same source code with `T = i32`.

---

## 4. Generic enums

```rust
enum Either<L, R> {
    Left(L),
    Right(R),
}

let e1: Either<i32, String> = Either::Left(5);
let e2: Either<i32, String> = Either::Right("hi".to_string());
```

`Result<T, E>` is the most-used generic enum:
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

---

## 5. Generic methods

You can have generic methods on a non-generic type:
```rust
struct Container { value: i32 }

impl Container {
    fn map_with<F, T>(&self, f: F) -> T
    where F: Fn(i32) -> T {
        f(self.value)
    }
}
```

…or on a generic type, where the impl block introduces the type parameter:
```rust
struct Pair<A, B> { first: A, second: B }

impl<A, B> Pair<A, B> {
    fn first(&self) -> &A { &self.first }
    fn second(&self) -> &B { &self.second }
    fn swap(self) -> Pair<B, A> {
        Pair { first: self.second, second: self.first }
    }
}
```

…or only for *specific* type arguments — a **specialized impl**:
```rust
impl Pair<f64, f64> {
    fn distance(&self) -> f64 {
        (self.first.powi(2) + self.second.powi(2)).sqrt()
    }
}
```

`distance` is callable only on `Pair<f64, f64>`, not on `Pair<i32, String>`. Compile-time enforced.

---

## 6. Monomorphization — what the compiler actually does

When you write a generic and use it with three concrete types:
```rust
fn first<T>(xs: &[T]) -> Option<&T> { xs.first() }

first(&[1u32, 2, 3]);
first(&["a", "b", "c"]);
first(&[1.0_f64]);
```

The compiler generates **three separate copies** of `first` at compile time, specialized for each type. This is **monomorphization**.

Consequences:
- **Zero runtime overhead.** No virtual dispatch, no boxing, no type-tag inspection. Each specialized copy is as fast as a hand-written non-generic version.
- **Each is fully inlinable.** A `largest::<i32>` call compiles to the same code as a hand-written i32 loop.
- **Binary size grows with usage.** A complex generic used with 50 types produces 50 specialized functions. Standard library generic types like `Vec<T>` are pervasive — but smart compiler caching and dead-code elimination keep this in check.

Java erases generics; Rust monomorphizes. This is why Rust generics produce code as fast as C templates and *faster* than Java generics (which dispatch through `Object` and require boxing for primitives).

---

## 7. Type inference for generics

The compiler usually figures out the type parameters from the arguments. When it can't, you provide them:

```rust
let v: Vec<i32> = Vec::new();         // annotate the binding
let v = Vec::<i32>::new();            // turbofish
let v: Vec<_> = (0..10).collect();    // annotate part, infer the rest
```

`collect()` is famously infer-hungry — you almost always need to tell it the target type:
```rust
let nums: Vec<i32> = (0..10).collect();
let nums = (0..10).collect::<Vec<i32>>();
```

---

## 8. Generic const parameters (briefly)

Since Rust 1.51, you can be generic over **values** too:

```rust
fn first_n<T: Copy, const N: usize>(xs: &[T]) -> [T; N] {
    let mut result = [xs[0]; N];
    for i in 0..N {
        result[i] = xs[i];
    }
    result
}

let arr: [i32; 3] = first_n::<_, 3>(&[1, 2, 3, 4, 5]);
```

`const N: usize` is a value parameter — fixed at compile time. Used heavily in low-level libraries (linear algebra, embedded). Most application code doesn't need const generics; recognize them when you see them.

---

## 9. Generic associated functions and the `Self` type

In `impl<T> Foo<T>`, `Self` means `Foo<T>`. Combined with `pub fn new(...) -> Self`:

```rust
impl<T> Pair<T, T> {
    pub fn pair(value: T) -> Self where T: Clone {
        Pair { first: value.clone(), second: value }
    }
}

let p = Pair::pair(5);          // Pair<i32, i32>
```

`Self` is preferred over writing the type out — survives renames.

---

## 10. Practical patterns

### 10.1 Builders and accumulators

```rust
struct Stack<T> {
    items: Vec<T>,
}

impl<T> Stack<T> {
    pub fn new() -> Self { Stack { items: Vec::new() } }
    pub fn push(&mut self, x: T) { self.items.push(x); }
    pub fn pop(&mut self) -> Option<T> { self.items.pop() }
    pub fn len(&self) -> usize { self.items.len() }
}
```

### 10.2 Wrappers over collections

```rust
struct Indexed<T> {
    items: Vec<T>,
    index: HashMap<String, usize>,
}
```

Generic over `T`; the index is fixed.

### 10.3 PhantomData — when you have a type parameter that the struct doesn't actually store

```rust
use std::marker::PhantomData;

struct Id<Kind> {
    value: u64,
    _phantom: PhantomData<Kind>,
}

struct User; struct Order;

let user_id: Id<User> = Id { value: 42, _phantom: PhantomData };
let order_id: Id<Order> = Id { value: 1, _phantom: PhantomData };
```

`Id<User>` and `Id<Order>` are distinct types, even though they store the same `u64`. The `PhantomData` carries the type parameter without taking space at runtime. Used heavily for typestate patterns and FFI bindings.

---

## 11. Generic functions with references and lifetimes

When generic types contain references, lifetimes show up too:

```rust
fn longest<'a, T>(xs: &'a [T]) -> &'a T
where T: Ord {
    xs.iter().max().unwrap()
}
```

Both lifetime parameters and type parameters share the angle brackets. Order doesn't matter syntactically; convention is lifetimes first.

---

## 12. A worked example

A simple key/value store generic over key and value types:

```rust
use std::collections::HashMap;
use std::hash::Hash;

struct Cache<K: Eq + Hash, V: Clone> {
    map: HashMap<K, V>,
}

impl<K: Eq + Hash, V: Clone> Cache<K, V> {
    pub fn new() -> Self {
        Cache { map: HashMap::new() }
    }

    pub fn get(&self, k: &K) -> Option<V> {
        self.map.get(k).cloned()
    }

    pub fn put(&mut self, k: K, v: V) {
        self.map.insert(k, v);
    }
}

let mut c: Cache<String, i32> = Cache::new();
c.put("a".to_string(), 1);
println!("{:?}", c.get(&"a".to_string()));     // Some(1)
```

Bounds: `K: Eq + Hash` (HashMap requires it) and `V: Clone` (so `get` can return an owned copy).

You'd evolve this — drop the `V: Clone` bound by returning `Option<&V>`, support borrowed lookups (`Q: ?Sized + Eq + Hash` where `K: Borrow<Q>`), and so on. Real library code is dense with bounds.

---

## 13. Compile-time errors with generics

Two common errors:

### 13.1 "the trait bound `T: Foo` is not satisfied"

You used `T` in a way that requires a trait — e.g. compared with `>`, but `T` doesn't implement `PartialOrd`. Add the bound: `<T: PartialOrd>` or `where T: PartialOrd`.

### 13.2 "type annotations needed"

The compiler can't infer the type parameters. Annotate the binding (`let xs: Vec<i32> = ...`), or use the turbofish (`Vec::<i32>::new()`).

---

## 14. Try this

1. Implement `fn max<T: PartialOrd + Copy>(xs: &[T]) -> T`. Why does it need `Copy`? Rewrite to return a reference and drop `Copy`.
2. Define `struct Tagged<T, Tag> { value: T, _tag: PhantomData<Tag> }`. Make `UserId` and `OrderId` newtypes via `Tagged<u64, User>` and `Tagged<u64, Order>`. Verify they're distinct types.
3. Why is monomorphization a binary-size concern? Compile a program that uses `Vec<u8>`, `Vec<u16>`, `Vec<u32>`, `Vec<u64>` and inspect the binary.
4. Predict and explain: which compile?
   ```rust
   fn id<T>(x: T) -> T { x }
   id(5);
   id::<i32>(5);
   id::<i64>(5);
   ```

---

**Next:** [Module 12 — Traits](./12-traits.md)
