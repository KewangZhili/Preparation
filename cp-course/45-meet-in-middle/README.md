# 45 — Meet in the Middle

> Goal: split a 2^n exhaustive search into two halves of 2^(n/2). For n ≤ 40, this is the difference between feasible and not.

---

## 1. The pattern

When brute-force is `2^n` (or `n!`) and `n ≈ 30–45`, split into two halves:
- Enumerate all "left half" combinations: O(2^(n/2)).
- Enumerate all "right half" combinations.
- Combine: for each left, find a matching right (binary search, hash, two pointers).

Total: O(2^(n/2) · log) instead of O(2^n).

---

## 2. Subset sum equals K (n ≤ 40)

**Problem.** Among n elements (n ≤ 40), is there a subset summing to k?

```java
static boolean subsetSum(long[] a, long k) {
    int n = a.length;
    int half = n / 2;
    long[] left = enumerate(a, 0, half);
    long[] right = enumerate(a, half, n);
    Arrays.sort(right);
    for (long x : left) {
        if (Arrays.binarySearch(right, k - x) >= 0) return true;
    }
    return false;
}
static long[] enumerate(long[] a, int lo, int hi) {
    int len = hi - lo;
    long[] sums = new long[1 << len];
    for (int mask = 0; mask < (1 << len); mask++) {
        long s = 0;
        for (int b = 0; b < len; b++) if ((mask & (1 << b)) != 0) s += a[lo + b];
        sums[mask] = s;
    }
    return sums;
}
```

For "count subsets summing to k", same shape but use `for each x in left, count right values == k - x` (sort + binary search both bounds).

---

## 3. 4-sum in O(n²) instead of O(n⁴)

For 4 arrays / 4-sum: enumerate all sums of pairs from arrays A, B (O(n²)). Hash. Same for C, D. Match.

---

## 4. Aspects to know

- [x] Recognize "n ≤ 40 with 2^n state" → MITM
- [x] Subset sum / closest sum to K
- [x] 4-sum pattern
- [x] Counting permutations / paths via two-half enumeration

---

**Next:** [problems.md](./problems.md), then [46-binary-search-on-answer](../46-binary-search-on-answer/).
