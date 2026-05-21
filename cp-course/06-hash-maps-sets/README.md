# 06 — Hash Maps and Hash Sets

> Goal: O(1) average lookup. The single most useful "auxiliary" data structure in CP after arrays.

---

## 1. The basics

| Op | Java `HashMap<K, V>` | Rust `HashMap<K, V>` |
|---|---|---|
| Insert | `m.put(k, v)` | `m.insert(k, v)` |
| Lookup | `m.get(k)` (returns `null` if absent) | `m.get(&k)` (returns `Option<&V>`) |
| Default-on-miss | `m.getOrDefault(k, def)` | `m.get(&k).copied().unwrap_or(def)` |
| Increment count | `m.merge(k, 1, Integer::sum)` | `*m.entry(k).or_insert(0) += 1` |
| Remove | `m.remove(k)` | `m.remove(&k)` |
| Iterate | `for (var e : m.entrySet())` | `for (k, v) in &m` |

Sets:
- Java: `HashSet<T>` — same API minus values.
- Rust: `HashSet<T>` — same.

Average O(1) for these ops. Worst case O(n) on adversarial input.

---

## 2. The classic CP idioms

### 2.1 Frequency counter

```java
HashMap<Long, Integer> cnt = new HashMap<>();
for (long x : a) cnt.merge(x, 1, Integer::sum);
```

```rust
let mut cnt: HashMap<i64, i32> = HashMap::new();
for &x in &a { *cnt.entry(x).or_insert(0) += 1; }
```

### 2.2 Two-sum / pair-with-target-sum

```java
HashMap<Long, Integer> seen = new HashMap<>();   // value → first index
for (int i = 0; i < n; i++) {
    Long need = k - a[i];
    if (seen.containsKey(need)) return new int[]{seen.get(need), i};
    seen.putIfAbsent(a[i], i);
}
```

### 2.3 Subarray-sum-equals-K (covered in [01-arrays](../01-arrays/problems.md))

Prefix sums + hash map. O(n).

### 2.4 De-duplication

```java
HashSet<Long> seen = new HashSet<>();
for (long x : a) if (seen.add(x)) /* first time */;
```

### 2.5 Set of seen states (BFS, DP memoization)

For DP / BFS where state is non-trivial, hash a state representation:
```java
HashMap<String, Integer> dp = new HashMap<>();    // string-encoded state → answer
```

For grid states or small int tuples, prefer encoding to a `long` to avoid `HashMap<int[], V>` (which compares by identity, not contents).

### 2.6 Group by a key

```java
HashMap<Integer, List<Integer>> groups = new HashMap<>();
for (int x : a) groups.computeIfAbsent(x % 7, k -> new ArrayList<>()).add(x);
```

```rust
let mut groups: HashMap<i64, Vec<i64>> = HashMap::new();
for &x in &a { groups.entry(x % 7).or_default().push(x); }
```

---

## 3. Anti-hash attacks (especially on Codeforces)

CF testers can construct inputs that hash all to the same bucket and turn your `HashMap` into O(n) per op → TLE. Defenses:

### 3.1 Java — salt your keys

```java
import java.util.concurrent.ThreadLocalRandom;

static final long SALT = ThreadLocalRandom.current().nextLong();

long hashed(long x) { return x ^ SALT; }

// or wrap a wrapper:
HashMap<Long, V> m = new HashMap<>();
m.put(hashed(realKey), v);
```

Or use **`TreeMap<K, V>`** — O(log n) but always — when you fear hash collisions.

### 3.2 Rust — `HashMap` is already SipHash, generally safe

Rust's default `HashMap` uses SipHash + per-process random key. Hard to attack. For deterministic ordering use `BTreeMap`.

For **speed** in CP (where you don't fear attacks), use the `FxHashMap` from `rustc-hash` — much faster but not cryptographically resistant. On CF, you can paste `FxHashMap` source if you really need it.

---

## 4. `HashMap` with `int[]` / arrays as keys

**Doesn't work directly** — arrays use identity equality.

Workarounds:
- Convert key to `String` or `List<Integer>` (`Arrays.asList(...)`).
- Hash to a single `long`. For two ints `(a, b)` with `b < 2^32`: `(long)a << 32 | (b & 0xFFFFFFFFL)`.

```java
HashMap<Long, Integer> m = new HashMap<>();
long key = ((long) a << 32) | (b & 0xFFFFFFFFL);
m.put(key, v);
```

Rust:
```rust
let mut m: HashMap<(i64, i64), i64> = HashMap::new();    // tuples are fine
m.insert((a, b), v);
```

Tuples in Rust are perfectly hashable. Use them.

---

## 5. `HashMap` vs `TreeMap` / `BTreeMap`

| | `HashMap` | `TreeMap` (Java) / `BTreeMap` (Rust) |
|---|---|---|
| Insert / get | O(1) avg | O(log n) |
| Iteration order | unspecified | sorted by key |
| Range queries | not supported | `subMap` / `range` |
| Adversarial-safe | depends | yes |

If you need:
- Order-preserving iteration → `TreeMap` / `BTreeMap`.
- Range queries (smallest key ≥ x, etc.) → `TreeMap` / `BTreeMap`.
- Just speed → `HashMap`.

For sets, same: `HashSet` vs `TreeSet` / `BTreeSet`.

---

## 6. Aspects to know

- [x] `HashMap<K, V>` ops (Java + Rust)
- [x] Frequency counting via `merge` / `entry().or_insert`
- [x] Two-sum / target-sum patterns
- [x] Subarray-sum-equals-K (prefix sum + map)
- [x] De-duplication, distinct count
- [x] Group-by
- [x] Anti-hash defense (salt / `TreeMap`)
- [x] `int[]` as key — workarounds
- [x] `HashSet` set algebra (Rust): `intersection`, `union`, `difference`
- [x] `TreeMap` / `BTreeMap` ranges: `floorKey`, `ceilingKey`, `range`, `subMap`

---

**Next:** [problems.md](./problems.md), then [07-heaps-priority-queue](../07-heaps-priority-queue/).
