# Module 13 — Collections

> Goal: choose the right collection and use it idiomatically. Rust's standard collections are smaller than Java's set, but every choice is sharp. After this module: `Vec`, `String`, `HashMap`, `BTreeMap`, `HashSet`, `BTreeSet`, `VecDeque`, `BinaryHeap` are reflexes.

The collections live in `std::collections`. Some types (`Vec`, `String`) are in the prelude; the rest you `use`.

---

## 1. `Vec<T>` — the workhorse

A heap-allocated, growable array. **Use it for anything sequential.**

```rust
let mut v: Vec<i32> = Vec::new();
v.push(1);
v.push(2);
v.push(3);

let v = vec![1, 2, 3];                  // macro literal
let v = vec![0; 100];                   // 100 zeros
let v = Vec::with_capacity(64);          // pre-allocate, grows on demand
```

Common operations:

```rust
v.len();                                 // length
v.is_empty();
v[0];                                    // panics if out of range
v.get(100);                              // returns Option<&T>; safe
v.first(); v.last();                     // Option<&T>

v.push(x);                               // append; amortized O(1)
v.pop();                                  // remove last; Option<T>
v.insert(0, x);                          // O(n)
v.remove(0);                              // O(n)
v.swap_remove(i);                        // O(1) — but doesn't preserve order

v.contains(&x);                          // O(n)
v.iter().position(|&y| y == x);         // Option<usize>

v.sort();                                // requires T: Ord
v.sort_by(|a, b| a.cmp(b));
v.sort_by_key(|x| x.field);
v.binary_search(&x);                     // requires sorted

v.iter().sum::<i32>();
v.iter().max();

v.extend(other.iter());                   // append all
v.append(&mut other);                     // move items from other into v
v.dedup();                                 // remove consecutive duplicates
v.retain(|x| pred(x));                   // keep only matching
v.clear();
```

`Vec` is a fat structure (ptr, len, cap). It owns its heap buffer. When dropped, the buffer is freed.

### 1.1 Iteration

Three ways:
```rust
for x in &v        { ... }      // x: &T   — shared iteration
for x in &mut v    { ... }      // x: &mut T — mutate in place
for x in v         { ... }      // x: T    — consumes v
```

`for x in v` moves; you can't use `v` after. Use `&v` if you'll keep the vec.

### 1.2 Capacity vs length

`v.len()` is the number of elements. `v.capacity()` is how many slots are allocated. `push` grows the buffer (typically doubling) when len reaches capacity. `Vec::with_capacity(n)` pre-sizes — useful when you know the count.

```rust
let mut v = Vec::with_capacity(1000);
for i in 0..1000 { v.push(i); }    // no reallocations
```

`v.shrink_to_fit()` frees unused capacity.

---

## 2. `VecDeque<T>` — double-ended queue

When you need O(1) insertion/removal at *both* ends:

```rust
use std::collections::VecDeque;

let mut q: VecDeque<i32> = VecDeque::new();
q.push_back(1);
q.push_back(2);
q.push_front(0);
q.pop_front();        // Some(0)
q.pop_back();         // Some(2)
```

A ring buffer under the hood. Use as a queue (push_back / pop_front) or stack (use Vec for stack — slightly cheaper).

---

## 3. `String` and `&str` — recap

Already covered in Module 08. Quick reminders:
- `String` — heap, growable, owned, UTF-8.
- `&str` — borrowed view of UTF-8 bytes.
- `String::new()`, `String::from(...)`, `"...".to_string()`, `format!("...")` to construct.
- `s.push(c)`, `s.push_str("..")` to append.
- `s.split(...)`, `s.lines()`, `s.chars()`, `s.bytes()` for iteration.

---

## 4. `HashMap<K, V>` — the workhorse map

Hash-based key/value store. Average O(1) lookup, insertion, removal.

```rust
use std::collections::HashMap;

let mut ages: HashMap<String, u32> = HashMap::new();
ages.insert("Alice".to_string(), 30);
ages.insert("Bob".to_string(), 25);

ages.get("Alice");                        // Option<&u32>
ages.get("Carol").copied().unwrap_or(0);   // u32
ages.contains_key("Alice");
ages.remove("Bob");
ages.len();

for (k, v) in &ages { println!("{}={}", k, v); }
for k in ages.keys() { ... }
for v in ages.values() { ... }
```

Keys must implement `Eq + Hash`. Most basic types do; for your structs, derive them:
```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct UserId(u64);
```

### 4.1 The `entry` API — atomic check-and-update

A common pattern: "increment the counter for this key; insert 1 if it doesn't exist". Don't write `if contains_key { let v = get_mut; *v += 1 } else { insert }`. Use `entry`:

```rust
let mut counts: HashMap<&str, u32> = HashMap::new();
for word in words {
    *counts.entry(word).or_insert(0) += 1;
}
```

`.entry(k)` returns an `Entry` enum that's either `Occupied` (the key exists) or `Vacant` (it doesn't). Methods like `or_insert`, `or_insert_with`, `and_modify` cover the common cases:

```rust
counts.entry(k).or_insert(0);                      // insert 0 if absent
counts.entry(k).or_insert_with(|| compute_value()); // lazy default
counts.entry(k).and_modify(|v| *v += 1).or_insert(1);
```

Use `entry` whenever a single key needs both check-and-write.

### 4.2 Iteration order is unspecified

`HashMap` does not preserve insertion order. The order may even change between program runs (the default hasher is randomized for DoS resistance). If you need deterministic ordering, use `BTreeMap`.

---

## 5. `BTreeMap<K, V>` — sorted map

A balanced B-tree. O(log n) operations. **Iterates in key order.**

```rust
use std::collections::BTreeMap;

let mut m: BTreeMap<i32, String> = BTreeMap::new();
m.insert(3, "three".to_string());
m.insert(1, "one".to_string());
m.insert(2, "two".to_string());

for (k, v) in &m { println!("{} {}", k, v); }    // 1, 2, 3 — sorted
```

Range operations:
```rust
for (k, v) in m.range(1..=2) { ... }        // entries with keys in [1, 2]
m.first_key_value();
m.last_key_value();
```

Use `BTreeMap` when you need:
- Ordered iteration.
- Range queries.
- Deterministic order across runs.

Otherwise, `HashMap` is faster.

---

## 6. `HashSet<T>` and `BTreeSet<T>`

`Set` is a `Map` with no value — just keys.

```rust
use std::collections::HashSet;

let mut seen: HashSet<i32> = HashSet::new();
seen.insert(1);
seen.insert(2);
seen.insert(1);                       // no-op
seen.contains(&1);
seen.len();                           // 2
```

`HashSet`: unsorted, O(1). `BTreeSet`: sorted, O(log n).

Set algebra:
```rust
let a: HashSet<_> = [1, 2, 3].into_iter().collect();
let b: HashSet<_> = [2, 3, 4].into_iter().collect();

a.intersection(&b);     // 2, 3
a.union(&b);            // 1, 2, 3, 4
a.difference(&b);       // 1
a.symmetric_difference(&b);  // 1, 4
```

These return iterators; collect them into a new set if needed.

---

## 7. `BinaryHeap<T>` — priority queue

A max-heap (largest element on top). O(log n) push and pop.

```rust
use std::collections::BinaryHeap;

let mut pq: BinaryHeap<i32> = BinaryHeap::new();
pq.push(3); pq.push(1); pq.push(2);
pq.peek();        // Some(&3)
pq.pop();         // Some(3)
pq.pop();         // Some(2)
```

For a *min*-heap, wrap with `std::cmp::Reverse`:
```rust
let mut min_heap: BinaryHeap<Reverse<i32>> = BinaryHeap::new();
min_heap.push(Reverse(3));
min_heap.pop();    // Some(Reverse(3)) — smallest
```

For custom orderings, implement `Ord` on your type or wrap with a custom `Cmp` newtype.

---

## 8. `LinkedList<T>` — almost never use

Doubly-linked list. Functionally correct, but cache-hostile and slower than `VecDeque` for almost every queue/deque pattern. The official guidance: prefer `Vec` or `VecDeque` unless you have a specific reason (often: needing O(1) splice).

---

## 9. Conversions

```rust
// Vec ↔ array
let v = vec![1, 2, 3];
let a: [i32; 3] = v.try_into().unwrap();
let v: Vec<i32> = [1, 2, 3].to_vec();

// Vec ↔ slice
let s: &[i32] = &v;
let v: Vec<i32> = s.to_vec();

// Vec → HashMap (pairs)
let pairs = vec![("a", 1), ("b", 2)];
let m: HashMap<_, _> = pairs.into_iter().collect();

// HashMap → Vec
let pairs: Vec<(_, _)> = m.into_iter().collect();
let keys: Vec<_> = m.keys().cloned().collect();

// Vec ↔ HashSet
let s: HashSet<_> = v.iter().copied().collect();
let v: Vec<_> = s.into_iter().collect();    // unsorted

// HashMap ↔ BTreeMap
let bm: BTreeMap<_, _> = hm.into_iter().collect();
```

`collect()` is the universal "build a collection from an iterator". It's polymorphic over the target type; usually annotate the result.

---

## 10. Choosing — quick decision tree

- Sequential, indexed: **`Vec`**.
- Sequential, queue/deque: **`VecDeque`**.
- Key/value, fast lookup, no order: **`HashMap`**.
- Key/value, sorted/ranged: **`BTreeMap`**.
- Set, fast contains: **`HashSet`**.
- Set, sorted: **`BTreeSet`**.
- Priority queue / top-K: **`BinaryHeap`**.
- Concurrent access: see Module 16/18 (`Mutex<HashMap>`, `dashmap` crate, etc.).
- Insertion-ordered map: not in `std`. Use the `indexmap` crate.

---

## 11. Two reference-flavor pitfalls

### 11.1 `HashMap::get` returns `Option<&V>`

You get a reference, not a copy:
```rust
let v: Option<&u32> = ages.get("Alice");
let v: u32 = ages.get("Alice").copied().unwrap_or(0);
let v: u32 = ages.get("Alice").cloned().unwrap_or(0);   // for non-Copy V
```

`.copied()` and `.cloned()` are the friendly converters.

### 11.2 Iterating while mutating — split the work

You can't insert into a `HashMap` while iterating it (compile error: borrow conflict). Collect changes first, then apply:

```rust
let mut m: HashMap<String, u32> = ...;
let to_remove: Vec<String> = m.iter()
    .filter(|(_, v)| **v == 0)
    .map(|(k, _)| k.clone())
    .collect();
for k in to_remove {
    m.remove(&k);
}
```

Or use `m.retain(|k, v| *v != 0);` — drop entries failing the predicate, in place.

---

## 12. A worked example — word frequency

```rust
use std::collections::HashMap;

fn word_counts(text: &str) -> HashMap<String, u32> {
    let mut counts = HashMap::new();
    for word in text.split_whitespace() {
        *counts.entry(word.to_lowercase()).or_insert(0) += 1;
    }
    counts
}

fn top_k(counts: &HashMap<String, u32>, k: usize) -> Vec<(String, u32)> {
    let mut pairs: Vec<_> = counts.iter().map(|(k, &v)| (k.clone(), v)).collect();
    pairs.sort_by(|a, b| b.1.cmp(&a.1));
    pairs.truncate(k);
    pairs
}

fn main() {
    let text = "the quick brown fox the quick fox";
    let counts = word_counts(text);
    for (w, c) in top_k(&counts, 3) {
        println!("{}: {}", w, c);
    }
}
```

`entry`+`or_insert` for atomic increment. Sort with `sort_by` and a custom comparator.

---

## 13. Try this

1. Implement `fn most_common_char(s: &str) -> Option<char>` returning the most frequent character.
2. Build a "two-sum": given `Vec<i32>` and a target, return `(i, j)` such that `xs[i] + xs[j] == target`. Use a `HashMap`.
3. Why does this not compile? Fix it.
   ```rust
   let mut m: HashMap<String, i32> = HashMap::new();
   m.insert("a".to_string(), 1);
   for (k, v) in &m {
       m.insert(k.clone() + "x", v + 1);
   }
   ```
4. Implement an LRU-ish cache backed by a `HashMap<K, V>` and a `VecDeque<K>`. (Real LRU caches use a doubly-linked-list-of-keys + map-of-iterators; a simple bounded approximation is fine.)

---

**Next:** [Module 14 — Error handling](./14-error-handling.md)
