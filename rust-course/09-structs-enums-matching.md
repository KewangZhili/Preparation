# Module 09 — Structs, Enums, Pattern Matching

> Goal: define your own types — structs (records of fields) and enums (sum / tagged-union types) — and consume them with pattern matching. After this module you can model any small domain (a `Point`, a `Shape`, a `Result`, a parse tree).

---

## 1. Structs — three flavors

### 1.1 Named-field struct (the usual)

```rust
struct Point {
    x: i32,
    y: i32,
}

let p = Point { x: 3, y: 4 };
println!("{} {}", p.x, p.y);
```

- Field-by-field construction with `Name { field: value, ... }`.
- Access with `.`.
- Field-init shorthand when local names match: `Point { x, y }` instead of `Point { x: x, y: y }`.
- Update syntax: `Point { x: 10, ..p }` — fields not listed are taken from `p` (using move semantics).

### 1.2 Tuple struct

When fields are positional and the names would be noise:

```rust
struct Color(u8, u8, u8);
struct Inches(f64);

let red = Color(255, 0, 0);
let h = Inches(72.0);
println!("{}", red.0);            // access by index
```

Often used as a *newtype* wrapper to give a primitive a domain meaning:
```rust
struct UserId(u64);
struct OrderId(u64);
```

`UserId` and `OrderId` are now distinct types — passing one where the other is expected is a compile error. Cheap, zero runtime cost (compiles away).

### 1.3 Unit struct

```rust
struct Unit;
let u = Unit;
```

No fields. Used as a marker, often to implement a trait without storing data.

---

## 2. Methods — `impl` blocks

Methods are defined in `impl` blocks separate from the struct:

```rust
struct Rectangle { width: u32, height: u32 }

impl Rectangle {
    // Associated function (no self) — like a static method
    fn new(width: u32, height: u32) -> Self {
        Self { width, height }
    }

    // Method — takes &self, doesn't mutate
    fn area(&self) -> u32 {
        self.width * self.height
    }

    // Method — takes &mut self
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }

    // Method — takes self, consumes the receiver
    fn into_pair(self) -> (u32, u32) {
        (self.width, self.height)
    }
}

let r = Rectangle::new(4, 6);     // associated function
println!("{}", r.area());          // method, auto-borrows &r

let mut r = r;
r.scale(2);                        // method, auto-borrows &mut r

let (w, h) = r.into_pair();        // consumes r
```

Three forms of receiver to recognize:
- `&self` — read-only access. Most common.
- `&mut self` — mutating.
- `self` — consumes the value.

Plus associated functions (no `self`) — typically named `new`, `with_*`, `from_*` — used as constructors. Called via `Type::function()`.

`Self` (capital) is shorthand for the type the impl is for.

You can have multiple `impl` blocks for the same type — useful for grouping methods or implementing different traits.

---

## 3. Default values — `Default` trait

```rust
#[derive(Default)]
struct Config {
    retries: u32,
    timeout_ms: u32,
    name: String,
}

let c = Config::default();           // all fields default-initialized
let c = Config { retries: 3, ..Default::default() };
```

Use `..Default::default()` to override a few fields and let the rest take their defaults.

For your own defaults, `impl Default for Config { fn default() -> Self { ... } }`.

---

## 4. `derive` — auto-implement common traits

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash, Default)]
struct User {
    id: u64,
    name: String,
}
```

These are the most-used. What each gives you:

- **`Debug`** — print with `{:?}`. Essential. Always derive `Debug` on data types unless there's a reason not to.
- **`Clone`** — provides `.clone()`. Required for many APIs.
- **`Copy`** — *also* require `Clone`; mark types small enough to copy implicitly. Rare for your own types.
- **`PartialEq` / `Eq`** — `==` and `!=`. `Eq` requires reflexivity; `f64` is `PartialEq` but not `Eq`.
- **`PartialOrd` / `Ord`** — comparisons.
- **`Hash`** — usable as a key in `HashMap`/`HashSet`.
- **`Default`** — provides `Default::default()`.

You'll see `#[derive(Debug, Clone)]` on most types; `#[derive(Debug, Clone, PartialEq, Eq, Hash)]` on key-shaped types.

---

## 5. Enums — sum types

An enum is a value that's exactly one of several **variants**, each carrying its own optional payload.

```rust
enum Direction {
    North,
    South,
    East,
    West,
}

enum Shape {
    Circle(f64),                            // tuple-like
    Rectangle { width: f64, height: f64 },  // struct-like
    Point,                                  // unit-like
}

let s = Shape::Rectangle { width: 3.0, height: 4.0 };
```

This is the same family as Java's `sealed interface` + records, ML's algebraic data types, TypeScript's discriminated unions. The compiler knows the closed set of variants; pattern matching can be checked exhaustively.

Common standard-library enums you'll meet:
- `Option<T>` — `Some(T)` or `None`. Nullable.
- `Result<T, E>` — `Ok(T)` or `Err(E)`. Fallible.

We'll use them everywhere starting now.

### 5.1 Methods on enums

Enums get `impl` blocks too:

```rust
impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Rectangle { width, height } => width * height,
            Shape::Point => 0.0,
        }
    }
}
```

`match` against `&self` produces references to the variants' fields automatically.

---

## 6. `Option<T>` — Rust's "no null"

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Rust has no null. If a value is "sometimes absent", use `Option<T>`.

```rust
fn find_user(id: u64) -> Option<User> { ... }

match find_user(42) {
    Some(u) => println!("got {}", u.name),
    None    => println!("no such user"),
}

// or:
if let Some(u) = find_user(42) {
    println!("got {}", u.name);
}
```

Common methods:
```rust
opt.is_some(); opt.is_none();
opt.unwrap();              // panics on None — use only when None is impossible
opt.expect("message");      // panics with custom message
opt.unwrap_or(default);
opt.unwrap_or_else(|| compute_default());
opt.unwrap_or_default();    // T::default()

opt.map(|x| x + 1);         // Option<T> -> Option<U>
opt.and_then(|x| f(x));     // flat map: Option<T> -> Option<U>
opt.filter(|x| pred(x));
opt.or(other_option);
opt.ok_or(error);            // Option<T> -> Result<T, E>
```

`?` short-circuits on `None` if the function returns `Option`:
```rust
fn first_word_len(s: &str) -> Option<usize> {
    let space = s.find(' ')?;       // None? early return None.
    Some(space)
}
```

---

## 7. Pattern matching, the full machinery

`match` is the primary consumer of enums and structured data. The patterns you can write are rich.

```rust
match value {
    pattern1 => arm1,
    pattern2 if guard => arm2,
    _ => fallback,
}
```

Patterns:

```rust
// Literals
match n {
    0 => ...,
    1 | 2 | 3 => ...,
    4..=10 => ...,
    _ => ...,
}

// Binding
match x {
    n @ 1..=10 => println!("got {}", n),       // bind n in this arm
    _ => (),
}

// Tuples
match pair {
    (0, 0) => "origin",
    (x, 0) => "on x-axis",
    (0, y) => "on y-axis",
    (x, y) => "elsewhere",
}

// Structs
match point {
    Point { x: 0, y: 0 } => ...,
    Point { x, y: 0 }    => ...,             // y is 0; bind x
    Point { x, y }        => ...,             // bind both
    Point { x, .. }       => ...,             // bind x; ignore others
}

// Enums
match shape {
    Shape::Circle(r) if r > 0.0 => ...,
    Shape::Rectangle { width, height } => ...,
    Shape::Point => ...,
    _ => unreachable!(),
}

// Guards
match n {
    x if x % 2 == 0 => "even",
    _ => "odd",
}

// References
match &v {
    &[]    => "empty",
    &[x]   => "one",
    &[x, y, ..] => "two or more",
}
```

Match arms must produce values of compatible types (`match` is an expression).

Match must be exhaustive. `_` is the wildcard, often used at the end.

### 7.1 `if let` and `while let`

Shortcuts for matching just one pattern:

```rust
if let Some(x) = opt {
    println!("got {}", x);
}

while let Some(x) = stack.pop() {
    process(x);
}
```

### 7.2 `let ... else`

For "extract or early-return":
```rust
let Some(user) = find_user(id) else {
    return Err("not found".into());
};
// user in scope here, normal path
```

Strict cousin of `if let` — the `else` branch must diverge (return/break/panic).

---

## 8. Visibility — `pub`

By default, a type and its fields are private to the module that defines it. To expose:

```rust
pub struct User {
    pub id: u64,
    pub name: String,
    age: u32,                // still private
}
```

Each field's visibility is independent. Methods inside `impl` follow the same rule:
```rust
impl User {
    pub fn new(id: u64, name: String) -> Self { ... }
    fn validate(&self) { ... }              // private helper
}
```

Module 10 returns to visibility.

---

## 9. A complete example — algebraic data types

```rust
#[derive(Debug, Clone, PartialEq)]
pub enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
    Triangle { a: f64, b: f64, c: f64 },
}

impl Shape {
    pub fn area(&self) -> f64 {
        match self {
            Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
            Shape::Rectangle { width, height } => width * height,
            Shape::Triangle { a, b, c } => {
                let s = (a + b + c) / 2.0;
                (s * (s - a) * (s - b) * (s - c)).sqrt()
            }
        }
    }
}

fn main() {
    let shapes = vec![
        Shape::Circle { radius: 1.0 },
        Shape::Rectangle { width: 2.0, height: 3.0 },
        Shape::Triangle { a: 3.0, b: 4.0, c: 5.0 },
    ];

    let total: f64 = shapes.iter().map(Shape::area).sum();
    println!("total area = {:.2}", total);
}
```

Sealed-by-default (you can't add a variant to `Shape` without modifying its source); exhaustive match; per-variant methods; cleanly cloneable, debuggable, comparable. This is idiomatic Rust modeling.

---

## 10. The newtype pattern

A *newtype* is a tuple-struct with one field, used to give a primitive a distinct type:

```rust
struct UserId(u64);
struct OrderId(u64);

fn ban(user: UserId) { ... }
let order: OrderId = OrderId(1);
// ban(order);     // ERROR — type mismatch
```

Compiles to the same machine code as raw `u64`s, but the type system prevents mixing them. Used pervasively in domain code to make incorrect calls impossible.

You usually want at least:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct UserId(u64);
```

So it can be printed, used in maps, compared. Sometimes you add methods:
```rust
impl UserId {
    pub fn new(id: u64) -> Self { Self(id) }
    pub fn value(&self) -> u64 { self.0 }
}
```

---

## 11. Try this

1. Define `enum LinkedList<T> { Cons(T, Box<LinkedList<T>>), Nil }`. Why does it need `Box`? (Hint: recursive size — without `Box`, the size is infinite.)
2. Implement `fn length<T>(l: &LinkedList<T>) -> usize` recursively using `match`. Then write it iteratively.
3. Define `enum Tree<T> { Leaf, Node(T, Box<Tree<T>>, Box<Tree<T>>) }`. Implement `fn height<T>(t: &Tree<T>) -> u32`.
4. Why does this not compile? Fix it in two ways.
   ```rust
   fn classify(n: i32) -> &str {
       match n {
           x if x < 0 => "negative",
           0 => "zero",
           _ => "positive",
       }
   }
   ```
   (Hint: returning `&str` from owned data — use `&'static str` or return `String`.)

---

**Next:** [Module 10 — Modules, crates, visibility](./10-modules-crates-visibility.md)
