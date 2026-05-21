# 16 — Sorting

> Goal: know which sort to use, what to do about Java's `Arrays.sort(int[])` worst case, and the contest-relevant non-comparison sorts.

---

## 1. The standard library

| Lang | API | Algorithm | Stable? |
|---|---|---|---|
| Java `Arrays.sort(int[])` | dual-pivot quicksort | unstable, **O(n²) worst case** |
| Java `Arrays.sort(Integer[])` / `Arrays.sort(Object[])` | TimSort | **stable**, O(n log n) guaranteed |
| Java `Arrays.sort(int[], Comparator)` | not directly possible (ints + comparator) | use `Integer[]` or `IntStream.boxed().sorted()` |
| Java `List.sort(Comparator)` | TimSort | stable, O(n log n) |
| Rust `Vec::sort` / `slice::sort` | TimSort | stable, O(n log n) |
| Rust `Vec::sort_unstable` | pattern-defeating quicksort | unstable, O(n log n) **worst case** (modern Rust) |

### 1.1 The Java `Arrays.sort(int[])` trap

Codeforces "anti-quicksort" tests construct adversarial inputs that take O(n²) on dual-pivot quicksort. **TLE awaits.** Two fixes:

```java
// Fix 1: random shuffle then sort
Random rng = new Random(42);
for (int i = n - 1; i > 0; i--) {
    int j = rng.nextInt(i + 1);
    int t = a[i]; a[i] = a[j]; a[j] = t;
}
Arrays.sort(a);

// Fix 2: box to Integer[] (TimSort)
Integer[] b = new Integer[n];
for (int i = 0; i < n; i++) b[i] = a[i];
Arrays.sort(b);
```

Modern Rust's `sort_unstable` is safe — uses pattern-defeating quicksort with O(n log n) worst case.

---

## 2. Sorting with a custom key/comparator

**Java:**
```java
// Sort by field
Arrays.sort(arr, (a, b) -> Integer.compare(a.x, b.x));

// Sort by multiple fields (lexicographic)
Arrays.sort(arr, (a, b) -> {
    int c = Integer.compare(a.x, b.x);
    return c != 0 ? c : Integer.compare(a.y, b.y);
});

// Reverse order
Arrays.sort(arr, Comparator.reverseOrder());
Arrays.sort(arr, (a, b) -> Integer.compare(b.x, a.x));    // descending by x
```

For `int[]` with a custom comparator, you have to box to `Integer[]` or sort indices and apply.

**Rust:**
```rust
v.sort();                              // natural order
v.sort_by(|a, b| a.x.cmp(&b.x));        // by field
v.sort_by_key(|x| x.x);                 // shorter for one-key sort
v.sort_by(|a, b| b.cmp(a));             // descending
v.sort_unstable_by_key(|x| x.x);        // unstable, faster
```

For sorting by multiple keys:
```rust
v.sort_by(|a, b| a.x.cmp(&b.x).then(a.y.cmp(&b.y)));
v.sort_by_key(|x| (x.x, x.y));           // tuple key — natural lexicographic
```

---

## 3. Counting sort — when range is small

When values are integers in `[0, K]` with `K` small (say ≤ 10⁶), counting sort runs in O(n + K).

**Java:**
```java
static int[] countingSort(int[] a, int K) {
    int[] cnt = new int[K + 1];
    for (int x : a) cnt[x]++;
    int[] out = new int[a.length];
    int idx = 0;
    for (int v = 0; v <= K; v++) for (int j = 0; j < cnt[v]; j++) out[idx++] = v;
    return out;
}
```

**Rust:**
```rust
fn counting_sort(a: &[i32], k: usize) -> Vec<i32> {
    let mut cnt = vec![0u32; k + 1];
    for &x in a { cnt[x as usize] += 1; }
    let mut out = Vec::with_capacity(a.len());
    for v in 0..=k { for _ in 0..cnt[v] { out.push(v as i32); } }
    out
}
```

---

## 4. Radix sort — for integers

For sorting `n` integers in `[0, 2^k)` faster than O(n log n), do `k / 8` passes of counting sort on each byte. O(n · k/8). Useful when `n` is huge and constants matter.

In CP, `Arrays.sort(long[])` (Java) / `Vec::sort_unstable` (Rust) is almost always fast enough. Radix sort templates are rarely needed before 2000.

---

## 5. Sort indices, not values

When you need the *positions* of elements after sorting (e.g. "for each element, where would it land?"):

**Java:**
```java
Integer[] idx = new Integer[n];
for (int i = 0; i < n; i++) idx[i] = i;
Arrays.sort(idx, (i, j) -> Integer.compare(a[i], a[j]));
```

**Rust:**
```rust
let mut idx: Vec<usize> = (0..n).collect();
idx.sort_by_key(|&i| a[i]);
```

This pattern is essential for offline-processing: sort queries by some key, process in order, write answers back to original indices.

---

## 6. Stable sort — when it matters

If your sort key has ties and you want to preserve original order among ties:
- Java: use `Arrays.sort(Object[])` / `List.sort` (TimSort, stable). `Arrays.sort(int[])` is *unstable*.
- Rust: `sort` (stable) vs `sort_unstable` (unstable).

Common case: sort by primary key, break ties by index → use stable sort with primary key only.

---

## 7. Aspects to know

- [x] Built-in sort APIs (Java + Rust)
- [x] Stable vs unstable
- [x] Java's `Arrays.sort(int[])` worst-case trap; the shuffle fix
- [x] Sort by custom key / multi-key
- [x] Sort indices instead of values
- [x] Counting sort for small ranges
- [x] Radix sort (rare; recognize)
- [x] Topological sort (in [34](../34-topological-sort/))
- [x] Pancake / bubble / insertion (rarely useful — recognize for tiny n or near-sorted)

---

**Next:** [problems.md](./problems.md), then [17-binary-search](../17-binary-search/).
