# 09 — Binary Search Trees

> Goal: ordered set/map operations in O(log n) per query — insert, delete, find, predecessor, successor, range count, k-th element.

---

## 1. The CP truth

In CP you almost never **implement** a BST. You use:
- Java: `TreeMap<K, V>` / `TreeSet<T>` (red-black tree).
- Rust: `BTreeMap<K, V>` / `BTreeSet<T>` (B-tree).

Both: O(log n) for all operations.

You hand-roll a BST (specifically: order-statistic tree / treap) only when you need:
- **Order statistics** — k-th element, count of elements `< x`. Java's `TreeSet` doesn't expose this in O(log n) (you'd need a Fenwick tree or PBDS-style trick). Rust's `BTreeSet` similarly doesn't.
- For order statistics in CP, use **Fenwick tree on compressed coordinates** ([14-fenwick-trees](../14-fenwick-trees/)) or a hand-rolled treap.

---

## 2. Java `TreeMap` / `TreeSet`

```java
TreeMap<Integer, Integer> m = new TreeMap<>();
m.put(3, 100); m.put(1, 200); m.put(2, 300);
m.firstKey();          // 1
m.lastKey();            // 3
m.floorKey(2);          // 2 (≤)
m.ceilingKey(2);        // 2 (≥)
m.lowerKey(2);          // 1 (<)
m.higherKey(2);         // 3 (>)
m.headMap(2, false);    // {1=200}     keys < 2
m.tailMap(2, true);     // {2=300, 3=100}    keys >= 2
m.subMap(1, true, 3, false);  // {1=200, 2=300}

for (Map.Entry<Integer,Integer> e : m.entrySet()) ...     // iterate sorted
```

`TreeSet`:
```java
TreeSet<Integer> s = new TreeSet<>();
s.add(5); s.add(3); s.add(7);
s.first(); s.last();
s.floor(6);        // 5
s.ceiling(6);      // 7
```

---

## 3. Rust `BTreeMap` / `BTreeSet`

```rust
use std::collections::BTreeMap;
let mut m: BTreeMap<i64, i64> = BTreeMap::new();
m.insert(3, 100); m.insert(1, 200); m.insert(2, 300);
m.range(..=2).next_back();           // largest key <= 2
m.range(2..).next();                  // smallest key >= 2
m.range(1..3);                        // half-open
```

```rust
use std::collections::BTreeSet;
let mut s: BTreeSet<i64> = BTreeSet::new();
s.insert(5); s.insert(3); s.insert(7);
s.range(..=6).next_back();            // floor(6) = 5
s.range(6..).next();                  // ceiling(6) = 7
```

---

## 4. Multiset

Java's `TreeSet` doesn't allow duplicates; Rust's `BTreeSet` doesn't either. For a multiset:
- Java: use `TreeMap<K, Integer>` where values are counts. Insert / remove via `merge`.
- Rust: same, `BTreeMap<K, i64>`.

```java
TreeMap<Integer, Integer> ms = new TreeMap<>();
void add(int x) { ms.merge(x, 1, Integer::sum); }
void remove(int x) {
    int c = ms.get(x);
    if (c == 1) ms.remove(x); else ms.put(x, c - 1);
}
```

---

## 5. When to hand-roll

If you genuinely need:
- "How many elements < x?" — count of elements in a range.
- "What's the k-th smallest element after deletions?"

The right tool is usually:
- A **Fenwick tree** with coordinate compression — module [14](../14-fenwick-trees/).
- A **policy-based ordered set** (C++) — Java/Rust don't have a stdlib equivalent.
- A **treap** or **balanced BST** with subtree sizes — heavyweight; rarely worth it for 1800.

For typical "insert, query smallest greater than x, delete" workflows, `TreeMap` / `BTreeMap` is enough.

---

## 6. Aspects to know

- [x] `TreeMap` / `TreeSet` API (Java)
- [x] `BTreeMap` / `BTreeSet` API (Rust)
- [x] Floor / ceiling / lower / higher
- [x] Range iteration (subMap / range)
- [x] Multiset via map of counts
- [x] When to use BST vs HashMap vs Fenwick tree
- [x] BST validation, BST construction (interview classics)

---

**Next:** [problems.md](./problems.md), then [10-tries](../10-tries/).
