# 17 — Binary Search

> Goal: master the *invariant-based* binary search template that handles every variant. The single most-failed-in-contest pattern after off-by-one in arrays.

---

## 1. The trap

Most beginners write binary search like this:
```java
int lo = 0, hi = n - 1;
while (lo <= hi) {
    int mid = (lo + hi) / 2;
    if (a[mid] == x) return mid;
    else if (a[mid] < x) lo = mid + 1;
    else hi = mid - 1;
}
return -1;
```

This works for "find x in a sorted array" — but most CP binary searches aren't that. They're "find smallest x such that P(x) is true". Beginners mash the bounds and get infinite loops.

**Use the invariant template below for everything.**

---

## 2. The invariant template — find smallest `x` with `P(x) = true`

Assumes `P` is **monotone**: there's some threshold `t` where `P(x)` is false for `x < t` and true for `x >= t`.

```java
int lo = 0, hi = n;        // hi is one past the maximum
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (P(mid)) hi = mid;
    else lo = mid + 1;
}
// invariant: lo == hi == smallest x in [0, n] where P(x) is true
// if no such x exists, lo == n
```

Key points:
- `lo + (hi - lo) / 2` instead of `(lo + hi) / 2` — avoids overflow.
- Loop condition: `lo < hi` (not `<=`).
- When `P(mid)` is true, the answer might still be at `mid` itself, so `hi = mid` (not `mid - 1`).
- When `P(mid)` is false, `mid` definitely isn't the answer, so `lo = mid + 1`.

Variants:
- **Largest `x` with `P(x) = true`**: search for "smallest with `!P(x)`" then subtract 1, OR mirror the template (slightly trickier — use the "smallest with P false" form).

---

## 3. Search in a sorted array

```java
// Find any index of x; -1 if absent
int find(int[] a, int x) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int m = lo + (hi - lo) / 2;
        if (a[m] < x) lo = m + 1;
        else if (a[m] > x) hi = m;
        else return m;
    }
    return -1;
}

// lower_bound: smallest index i with a[i] >= x
int lowerBound(int[] a, int x) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int m = lo + (hi - lo) / 2;
        if (a[m] < x) lo = m + 1;
        else hi = m;
    }
    return lo;
}

// upper_bound: smallest index i with a[i] > x
int upperBound(int[] a, int x) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int m = lo + (hi - lo) / 2;
        if (a[m] <= x) lo = m + 1;
        else hi = m;
    }
    return lo;
}
```

`upperBound - lowerBound` = count of `x` in `a`.

---

## 4. Java standard library

`Arrays.binarySearch(a, x)` returns:
- non-negative index if found,
- `-(insertion_point) - 1` if not found.

Confusingly designed. Roll your own `lowerBound` / `upperBound` instead.

For `TreeMap`/`TreeSet`: `floorKey`, `ceilingKey`, `lowerKey`, `higherKey` give what you want.

---

## 5. Rust standard library

```rust
let i = a.binary_search(&x);          // Result<usize, usize>
//   Ok(i)   — found at i
//   Err(i)  — would be inserted at i

let pos = a.partition_point(|&y| y < x);   // lower_bound (Rust 1.52+)
let pos = a.partition_point(|&y| y <= x);  // upper_bound
```

`partition_point` is the cleanest way. `partition_point(|&y| y < x)` returns the first index where the predicate flips from true to false — exactly `lower_bound`.

---

## 6. Binary search on the answer

When the *answer space* is monotone but the *array isn't*, binary-search the answer.

Pattern: "What's the smallest/largest X such that we can do task T?"
- Define `feasible(X)` returning `bool`.
- If `feasible(X)` is monotone in X, binary search.

This is huge in CP. Module [46-binary-search-on-answer](../46-binary-search-on-answer/) has a dedicated chapter.

---

## 7. Binary search on doubles (for continuous parameters)

```java
double lo = 0, hi = 1e9;
for (int it = 0; it < 100; it++) {
    double mid = (lo + hi) / 2;
    if (feasible(mid)) hi = mid;
    else lo = mid;
}
// lo ≈ hi ≈ answer to ~30 binary digits
```

Run a fixed number of iterations (~100 = 30 decimal digits) instead of comparing `lo < hi` (floating-point comparison is unreliable).

---

## 8. Aspects to know

- [x] The invariant template (smallest x with P(x))
- [x] lower_bound / upper_bound / count
- [x] Java `Arrays.binarySearch` quirks
- [x] Rust `partition_point`
- [x] Search in sorted matrix
- [x] Search in rotated sorted array
- [x] Peak finding (modified BS)
- [x] Binary search on the answer (BS-on-answer)
- [x] Binary search on doubles
- [x] Binary search on the segment tree (descend looking for k-th element)
- [x] Galloping search (BS variant for skewed inputs — rare)

---

**Next:** [problems.md](./problems.md), then [18-two-pointers](../18-two-pointers/).
