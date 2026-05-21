# Module 12 — Traits

> Goal: master Rust's main abstraction tool. Define traits, implement them, use them as bounds on generics, dispatch dynamically with `dyn Trait`. Learn the standard-library traits everyone implements and the patterns built on top of them.

Traits are Rust's answer to interfaces (Java), type classes (Haskell), and protocols (Swift). They're the glue between types.

---

## 1. Defining and implementing a trait

```rust
trait Greet {
    fn greet(&self) -> String;
}

struct Friendly { name: String }

impl Greet for Friendly {
    fn greet(&self) -> String {
        format!("Hello, {}!", self.name)
    }
}

let f = Friendly { name: "Alice".to_string() };
println!("{}", f.greet());           // "Hello, Alice!"
```

Reads as: "the trait `Greet` requires a method `greet` returning `String`. The struct `Friendly` has an implementation."

A trait is a contract. Any type implementing it can be used wherever the trait is expected.

---

## 2. Default method bodies

Trait methods can have default implementations:
```rust
trait Greet {
    fn name(&self) -> &str;
    fn greet(&self) -> String {
        format!("Hello, {}!", self.name())     // uses required method
    }
}

struct A { n: String }
impl Greet for A {
    fn name(&self) -> &str { &self.n }       // gets greet() for free
}
```

A default lets the implementor override or accept the default. Used heavily in std (e.g. `Iterator` provides 60+ default methods built on top of `next`).

---

## 3. Multiple methods, associated types, associated constants

A trait can have:
- multiple method signatures (required or with defaults),
- associated types (`type Item;`),
- associated constants (`const MAX: u32 = 100;`),
- generic methods of its own.

```rust
trait Container {
    type Item;                                  // associated type
    const NAME: &'static str;                   // associated constant

    fn get(&self, i: usize) -> Option<&Self::Item>;
    fn len(&self) -> usize;
    fn is_empty(&self) -> bool { self.len() == 0 }
}

struct VecOfInts { data: Vec<i32> }

impl Container for VecOfInts {
    type Item = i32;
    const NAME: &'static str = "VecOfInts";

    fn get(&self, i: usize) -> Option<&Self::Item> { self.data.get(i) }
    fn len(&self) -> usize { self.data.len() }
}
```

Associated types are used when the trait *determines* a related type per implementor — `Iterator::Item`, `Add::Output`. Generic parameters are used when the *caller* picks. Use associated types when there's exactly one natural choice per implementor.

---

## 4. Trait bounds — generic over "things implementing X"

The most-used trait pattern:

```rust
fn greet_all<T: Greet>(xs: &[T]) {
    for x in xs {
        println!("{}", x.greet());
    }
}
```

`T: Greet` reads as "T implements Greet". Inside the function you can call `Greet`'s methods on a `T`.

Multiple bounds:
```rust
fn process<T: Greet + Clone + std::fmt::Debug>(x: T) { ... }
```

Or with `where`:
```rust
fn process<T>(x: T)
where T: Greet + Clone + std::fmt::Debug { ... }
```

`where` clauses become essential for complex bounds and keep the function signature readable.

### 4.1 `impl Trait` — sugar for "some type implementing"

In return position and (since 2024) parameter position:

```rust
fn make_greeter() -> impl Greet {                       // returns "some Greet"
    Friendly { name: "Alice".to_string() }
}

fn print_greeter(g: impl Greet) { println!("{}", g.greet()); }
```

The compiler chooses a concrete type at compile time; the caller doesn't see it. This is **static dispatch** — no runtime overhead. Every `impl Trait` resolves to one specific type per call site.

---

## 5. `dyn Trait` — dynamic dispatch

Sometimes you need a *single* type that can hold any of several implementations — heterogeneous collections, plugin systems, runtime polymorphism. Use **trait objects**:

```rust
let g: Box<dyn Greet> = Box::new(Friendly { name: "Alice".to_string() });
let v: Vec<Box<dyn Greet>> = vec![
    Box::new(Friendly { name: "Alice".to_string() }),
    // Box<another type implementing Greet>
];

for g in &v {
    println!("{}", g.greet());
}
```

`Box<dyn Greet>` is a fat pointer: data pointer + vtable pointer. Method calls dispatch through the vtable at runtime — like Java's virtual methods.

Trade-offs:
- `impl Trait` / generic — static dispatch, monomorphization, fast, larger binary.
- `dyn Trait` — dynamic dispatch, single binary copy, indirect call.

You use `dyn` when you genuinely need a heterogeneous collection or runtime selection. For `fn` signatures with one trait-bounded parameter, prefer `impl Trait` or generics.

### 5.1 Object safety

Not every trait can be a `dyn` trait. The trait must be **object-safe** — roughly: no generic methods, no `Self` returned by value, no associated functions without `self`. Most traits are object-safe; the compiler tells you when one isn't.

---

## 6. The "must-know" standard traits

These show up everywhere. You'll either implement (often via `derive`) or use them.

### 6.1 `Debug` and `Display`

```rust
#[derive(Debug)]
struct Point { x: i32, y: i32 }

println!("{:?}", Point { x: 1, y: 2 });    // Point { x: 1, y: 2 }
println!("{:#?}", Point { x: 1, y: 2 });   // pretty-printed
```

`{:?}` uses `Debug`; `{}` uses `Display`. `Debug` is for developers (always derive it); `Display` is for users (impl by hand for user-facing output):

```rust
impl std::fmt::Display for Point {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}
```

### 6.2 Equality and ordering

- `PartialEq` / `Eq` — `==` and `!=`. `Eq` requires reflexivity (`x == x` always; `f64::NAN` breaks this, hence `f64: PartialEq` not `Eq`).
- `PartialOrd` / `Ord` — comparisons. `Ord` requires total ordering.
- `Hash` — for hash maps.

Usually derived:
```rust
#[derive(PartialEq, Eq, Hash, PartialOrd, Ord)]
struct Money(u64);
```

### 6.3 `Clone` and `Copy`

- `Clone` — explicit `.clone()`.
- `Copy` — values are duplicated implicitly on assignment / pass. Implies `Clone`.

Derive `Clone` for any type whose fields are `Clone`. Derive `Copy` only for tiny stack-only types.

### 6.4 `Default`

```rust
#[derive(Default)]
struct Config { retries: u32, timeout_ms: u64 }

let c = Config::default();    // retries: 0, timeout_ms: 0
```

For types where the default is sensible.

### 6.5 `From` and `Into`

`From<T> for U` declares "you can build a U from a T". `Into<U>` is automatically implemented if `From<T> for U` is — they're two sides of the same conversion.

```rust
struct Celsius(f64);
struct Fahrenheit(f64);

impl From<Celsius> for Fahrenheit {
    fn from(c: Celsius) -> Self {
        Fahrenheit(c.0 * 9.0 / 5.0 + 32.0)
    }
}

let f: Fahrenheit = Celsius(100.0).into();          // uses From -> Into
let f = Fahrenheit::from(Celsius(100.0));
```

The `?` operator (Module 14) auto-converts errors via `From`, which is one of the most-used patterns.

`TryFrom` / `TryInto` are the fallible counterparts — return `Result`.

### 6.6 `Iterator`

```rust
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    // 60+ default methods: map, filter, fold, collect, ...
}
```

Implement `next`; get `map`, `filter`, `fold`, `collect`, `take`, `skip`, `chain`, `zip`, `enumerate`, ... for free. Module 15.

### 6.7 `Drop`

A custom destructor:
```rust
impl Drop for Resource {
    fn drop(&mut self) {
        println!("releasing");
    }
}
```

You implement `Drop` when you own a non-memory resource (file handle, socket, mutex). Module 5 covered this.

### 6.8 `Deref` and `DerefMut`

Make a smart-pointer type behave like its inner value when accessed:
```rust
struct MyBox<T>(T);

impl<T> std::ops::Deref for MyBox<T> {
    type Target = T;
    fn deref(&self) -> &T { &self.0 }
}

let b = MyBox(String::from("hi"));
let len = b.len();        // String::len via auto-deref through Deref
```

This is what makes `Box`, `Rc`, `Arc`, `String -> &str` automatic. Module 16.

### 6.9 Operator overloading

Operators are traits in `std::ops`:
- `Add`, `Sub`, `Mul`, `Div`, `Rem` — `+ - * / %`.
- `BitAnd`, `BitOr`, `BitXor`, `Shl`, `Shr` — bitwise.
- `AddAssign`, `SubAssign`, ... — `+= -= ...`.
- `Index`, `IndexMut` — `xs[i]`.
- `Neg` — unary `-`.
- `Not` — `!`.

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy)]
struct V2 { x: f64, y: f64 }

impl Add for V2 {
    type Output = V2;
    fn add(self, rhs: V2) -> V2 { V2 { x: self.x + rhs.x, y: self.y + rhs.y } }
}

let v = V2 { x: 1.0, y: 2.0 } + V2 { x: 3.0, y: 4.0 };
```

Implement operators only when they have an obvious meaning for your type.

---

## 7. The orphan rule

You can implement a trait for a type only if **either the trait or the type is local to your crate**. You can't implement someone else's trait on someone else's type:

```rust
// In your crate:
impl Display for Vec<i32> { ... }       // ERROR — both foreign
impl Display for MyType { ... }          // OK — MyType is yours
impl MyTrait for Vec<i32> { ... }        // OK — MyTrait is yours
```

Why: prevents two crates from independently implementing the same trait/type combo and producing conflicting impls. Worked around with the **newtype pattern**:
```rust
struct MyVec(Vec<i32>);
impl Display for MyVec { ... }
```

---

## 8. Blanket implementations

A trait can be implemented for *all* types matching some bound:
```rust
impl<T: Display> ToString for T { ... }      // standard library
```

This is how `to_string()` works on anything implementing `Display`. The compiler generates the impl per concrete type that satisfies the bound. Powerful — used heavily in std and crates like `serde`.

---

## 9. Trait inheritance — supertraits

A trait can require other traits:
```rust
trait Serializable: Debug + Clone { ... }
```

Implementors of `Serializable` must also implement `Debug` and `Clone`. Inside `Serializable`'s default methods, you can call `Debug` and `Clone` methods on `Self`.

This isn't the same as Java's "extends" — there's no "subtype relationship" between traits. It's just additional bounds.

---

## 10. The "extension trait" pattern

Add methods to existing types by introducing a trait:
```rust
trait IteratorExt: Iterator {
    fn print_all(self)
    where Self: Sized,
          Self::Item: std::fmt::Debug {
        for x in self {
            println!("{:?}", x);
        }
    }
}

impl<T: Iterator> IteratorExt for T {}      // blanket impl

vec![1, 2, 3].iter().print_all();
```

Now any iterator gets `.print_all()` if you `use IteratorExt;`. Standard pattern in libraries that augment built-in types (`itertools`, `async-trait`).

---

## 11. `where` clauses with associated types

Bounds can use associated types:
```rust
fn sum_into<I, S>(it: I) -> S
where
    I: IntoIterator,
    I::Item: Into<S>,
    S: std::iter::Sum,
{
    it.into_iter().map(Into::into).sum()
}
```

Reading dense bounds is a learnable skill; library code (especially around iterators and async) leans on this.

---

## 12. A complete worked example

```rust
use std::fmt;

trait Animal: fmt::Debug {
    fn name(&self) -> &str;
    fn sound(&self) -> String;

    fn describe(&self) -> String {
        format!("{} says {}", self.name(), self.sound())
    }
}

#[derive(Debug)]
struct Dog(String);
#[derive(Debug)]
struct Cat(String);

impl Animal for Dog {
    fn name(&self) -> &str { &self.0 }
    fn sound(&self) -> String { "woof".to_string() }
}

impl Animal for Cat {
    fn name(&self) -> &str { &self.0 }
    fn sound(&self) -> String { "meow".to_string() }
}

fn make_zoo() -> Vec<Box<dyn Animal>> {
    vec![
        Box::new(Dog("Rex".to_string())),
        Box::new(Cat("Mittens".to_string())),
    ]
}

fn main() {
    for a in make_zoo() {
        println!("{}", a.describe());
    }
}
```

`Vec<Box<dyn Animal>>` — heterogeneous collection. `dyn Animal` requires `Animal` to be object-safe (it is). The vtable handles dispatch.

If you only had one type, you'd use a generic and skip `dyn`:
```rust
fn describe_all<A: Animal>(animals: &[A]) {
    for a in animals {
        println!("{}", a.describe());
    }
}
```

---

## 13. Practical guidelines

- **Derive freely.** `#[derive(Debug, Clone)]` on data types is almost always right.
- **Default to static dispatch** (`impl Trait` / generics). Reach for `dyn Trait` when you need a heterogeneous collection or trait object.
- **Use associated types when there's one natural choice per impl** (Iterator); generic parameters when the caller picks (HashMap<K, V>).
- **`From`/`Into` for clean conversions; `TryFrom`/`TryInto` for fallible ones.**
- **Newtype pattern** — work around the orphan rule when implementing foreign traits.

---

## 14. Try this

1. Define `trait Shape { fn area(&self) -> f64; }`. Implement for `Circle`, `Rectangle`. Write `fn total_area(shapes: &[Box<dyn Shape>]) -> f64`.
2. Implement `From<&str> for UserId` so `let id: UserId = "U1234".into();` works.
3. Write `trait JsonLike { fn to_json(&self) -> String; }` with default methods that use `Debug`. Implement for an `i32` newtype. (Note the orphan rule — you can't `impl JsonLike for i32`.)
4. Why does this not compile? What's `dyn`-incompatible about it?
   ```rust
   trait Foo {
       fn one<T>(&self, x: T);
   }
   let f: Box<dyn Foo> = ...;
   ```

---

**Next:** [Module 13 — Collections](./13-collections.md)
