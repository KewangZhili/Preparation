# 22 — Divide and Conquer

> Goal: split → solve → combine. Underlies merge sort, quicksort, FFT, and the *Divide and Conquer DP optimization*.

---

## 1. The pattern

```
solve(problem):
    if problem is small: solve directly
    else:
        split problem into subproblems
        solve each recursively
        combine results
```

Time complexity often follows the master theorem:
`T(n) = a · T(n/b) + f(n)`. For example:
- Merge sort: `T(n) = 2T(n/2) + O(n)` → O(n log n).
- Karatsuba: `T(n) = 3T(n/2) + O(n)` → O(n^log2(3)) ≈ O(n^1.585).
- Strassen matrix mul: `T(n) = 7T(n/2) + O(n^2)`.

---

## 2. Merge sort + inversions

(See [01-arrays](../01-arrays/problems.md) P16 for inversion counting.)

The key pattern: when merging two halves, you can compute statistics that "cross" the boundary in O(n) per level → O(n log n) total.

This is the "divide and conquer with merge" idiom.

---

## 3. Quicksort + quickselect

Quicksort: pick pivot, partition, recurse on both sides. Average O(n log n), worst O(n²).

Quickselect: same, but only recurse into the side containing the answer. Average O(n).

(Both shown in [01-arrays](../01-arrays/) and [16-sorting](../16-sorting/).)

---

## 4. Maximum subarray (D&C version of Kadane)

For pedagogical interest. Kadane is O(n) and simpler.

```java
static long maxSubarray(long[] a, int l, int r) {
    if (l == r) return a[l];
    int m = (l + r) >>> 1;
    long left  = maxSubarray(a, l, m);
    long right = maxSubarray(a, m + 1, r);
    long crossL = Long.MIN_VALUE, sum = 0;
    for (int i = m; i >= l; i--) { sum += a[i]; crossL = Math.max(crossL, sum); }
    long crossR = Long.MIN_VALUE; sum = 0;
    for (int i = m + 1; i <= r; i++) { sum += a[i]; crossR = Math.max(crossR, sum); }
    return Math.max(Math.max(left, right), crossL + crossR);
}
```

O(n log n). Exists mainly as a D&C illustration.

---

## 5. Closest pair of points (D&C, O(n log n))

Sort points by x. Recursively find closest pair in each half. Then check pairs that *cross* the dividing strip in O(n) given a y-sorted strip.

Useful for computational geometry. Module [43](../43-geometry-basic/) has more.

---

## 6. Power: `a^b` via D&C

```java
static long power(long a, long b, long mod) {
    if (b == 0) return 1;
    long half = power(a, b / 2, mod);
    long sq = half * half % mod;
    return (b % 2 == 1) ? sq * a % mod : sq;
}
```

Iterative version (more common in CP):
```java
static long power(long a, long b, long mod) {
    long r = 1 % mod;
    a %= mod;
    while (b > 0) {
        if ((b & 1) == 1) r = r * a % mod;
        a = a * a % mod;
        b >>= 1;
    }
    return r;
}
```

O(log b). Used everywhere in modular arithmetic / number theory.

---

## 7. CDQ divide and conquer

For offline processing of "queries that depend on prior events", split by time, recursively process left half (insertions), then for each right-half query count contributions from left-half insertions, then process right half.

Used for 3D inversions, dynamic problems made offline. Heavyweight; rarely needed below 2200.

---

## 8. Aspects to know

- [x] Master theorem (basic recognition)
- [x] Merge sort + inversions
- [x] Quickselect for k-th
- [x] Power by squaring (modular)
- [x] Maximum subarray D&C (mostly pedagogical)
- [x] Closest pair of points
- [x] Karatsuba multiplication (recognize)
- [x] FFT for polynomial multiplication (recognize; rare below 2000)
- [x] CDQ divide and conquer (advanced)

---

**Next:** [problems.md](./problems.md), then [23-greedy](../23-greedy/).
