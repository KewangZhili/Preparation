# 17 — Binary Search — Problems

---

## P1 — `lowerBound` / `upperBound`

(See README — used directly.)

---

## P2 — Find first / last position of element in sorted array

**Approach.** First = `lowerBound(a, x)`. Last = `upperBound(a, x) - 1`. Verify the index exists and matches.

```java
int[] firstAndLast(int[] a, int x) {
    int lo = lowerBound(a, x);
    if (lo == a.length || a[lo] != x) return new int[]{-1, -1};
    int hi = upperBound(a, x) - 1;
    return new int[]{lo, hi};
}
```

---

## P3 — Peak element (find any peak)

**Problem.** Array where adjacent values differ; a *peak* is `a[i] > a[i-1]` and `a[i] > a[i+1]` (or boundary). Find any peak in O(log n).

**Approach.** Binary search: if `a[mid] > a[mid+1]`, peak is in `[lo, mid]`; else in `[mid+1, hi]`.

```java
static int peak(int[] a) {
    int lo = 0, hi = a.length - 1;
    while (lo < hi) {
        int m = lo + (hi - lo) / 2;
        if (a[m] > a[m + 1]) hi = m;
        else lo = m + 1;
    }
    return lo;
}
```

---

## P4 — Search in rotated sorted array

**Problem.** Sorted array rotated at some pivot; no duplicates. Find `x` in O(log n).

**Approach.** Standard binary search with extra logic: at each step, exactly one of [lo..mid] or [mid..hi] is sorted. Decide which side x can be in.

```java
static int searchRotated(int[] a, int x) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int m = (lo + hi) >>> 1;
        if (a[m] == x) return m;
        if (a[lo] <= a[m]) {
            if (a[lo] <= x && x < a[m]) hi = m - 1;
            else lo = m + 1;
        } else {
            if (a[m] < x && x <= a[hi]) lo = m + 1;
            else hi = m - 1;
        }
    }
    return -1;
}
```

---

## P5 — K-th element in a sorted matrix

**Problem.** N×N matrix where each row and column is sorted. Find k-th smallest.

**Approach (BS on value).** Binary search on the value `v`; count how many entries `≤ v` (linear scan from top-right of matrix in O(N)). Find the smallest `v` such that count ≥ k.

```java
static int kthSorted(int[][] m, int k) {
    int n = m.length;
    int lo = m[0][0], hi = m[n - 1][n - 1];
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        int cnt = 0;
        int r = n - 1, c = 0;
        while (r >= 0 && c < n) {
            if (m[r][c] <= mid) { cnt += r + 1; c++; }
            else r--;
        }
        if (cnt >= k) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

---

## P6 — Allocate books / minimum max page (BS on answer)

**Problem.** N books with page counts `p[]`. Distribute to M students contiguously. Minimize the max load.

**Approach.** BS on the answer: smallest max-load `X` such that we can split into `≤ M` contiguous groups, each with sum ≤ X. Greedy `feasible(X)` in O(n).

```java
static int allocate(int[] p, int m) {
    int lo = Arrays.stream(p).max().getAsInt();
    int hi = Arrays.stream(p).sum();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canSplit(p, m, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
static boolean canSplit(int[] p, int m, int max) {
    int groups = 1, cur = 0;
    for (int x : p) {
        if (cur + x > max) { groups++; cur = x; }
        else cur += x;
    }
    return groups <= m;
}
```

This pattern (BS + greedy feasibility) is THE bread and butter of 1500–1800 CP. Module [46](../46-binary-search-on-answer/) has more.

---

## P7 — Aggressive cows / minimum max distance (variant)

**Problem.** N stalls along a line at positions `x[]`. Place K cows to maximize the minimum gap.

**Approach.** Sort `x`. BS on the answer `d`. `feasible(d)`: greedily place cow at `x[0]`; place next cow at the first stall ≥ previous + `d`. Count how many fit.

```java
static int aggressiveCows(int[] x, int k) {
    Arrays.sort(x);
    int lo = 1, hi = x[x.length - 1] - x[0];
    while (lo < hi) {
        int mid = lo + (hi - lo + 1) / 2;        // upper-mid for "largest with P"
        if (feasible(x, k, mid)) lo = mid;
        else hi = mid - 1;
    }
    return lo;
}
static boolean feasible(int[] x, int k, int d) {
    int placed = 1, last = x[0];
    for (int i = 1; i < x.length; i++) {
        if (x[i] - last >= d) { placed++; last = x[i]; if (placed >= k) return true; }
    }
    return false;
}
```

Note the upper-mid `(lo + hi + 1) / 2` for "largest with P true" search. Easy to flip the wrong way — when in doubt, run on tiny inputs.

---

## Practice list

- LeetCode 33, 34, 74, 153, 162, 410, 875, 1011, 4 (median of two sorted arrays)
- CF 1118D (or D2), 977D, 670D, 1117C
- CF Problemset filter "binary search" rated 1300–1800
- CF Edu — "Binary Search" course

---

**Next:** [18-two-pointers](../18-two-pointers/)
