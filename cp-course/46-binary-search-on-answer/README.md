# 46 — Binary Search on the Answer

> Goal: recognize the BS-on-answer pattern. It's responsible for ~20% of CF Div2 D problems.

---

## 1. The pattern

You have a problem asking "smallest/largest X such that P(X) is true". If `P` is monotone in X, BS on X.

The hard part is identifying:
1. **The monotone variable** (the answer).
2. **The feasibility check** (`feasible(X)`).

---

## 2. Step-by-step recipe

1. Read the problem. Identify what's being optimized.
2. Ask: "If I'm given a target value V, can I efficiently check whether the answer can be ≤ V (or ≥ V)?"
3. If yes → BS on V.
4. Determine search range `[lo, hi]`.
5. Write `feasible(V)`.
6. Standard BS template.

---

## 3. Examples

### 3.1 Aggressive cows / minimum max distance

(Already in [17](../17-binary-search/problems.md) P7.)

### 3.2 Allocate books / minimum max load

(Already in [17](../17-binary-search/problems.md) P6.)

### 3.3 Minimum days to make M bouquets

**Problem.** Bloom day for each flower. Need M bouquets, each of K consecutive flowers (in a row). Earliest day to bloom enough?

`feasible(D)`: count consecutive runs of length ≥ K of flowers blooming by D; check if ≥ M bouquets possible.

```java
static int minDays(int[] bloom, int m, int k) {
    int n = bloom.length;
    if ((long) m * k > n) return -1;
    int lo = Integer.MAX_VALUE, hi = 0;
    for (int x : bloom) { lo = Math.min(lo, x); hi = Math.max(hi, x); }
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canMake(bloom, m, k, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
static boolean canMake(int[] bloom, int m, int k, int day) {
    int bouquets = 0, run = 0;
    for (int x : bloom) {
        if (x <= day) { run++; if (run == k) { bouquets++; run = 0; } }
        else run = 0;
    }
    return bouquets >= m;
}
```

LeetCode 1482.

### 3.4 Capacity to ship within D days

LeetCode 1011. Same shape: BS on capacity; greedy feasibility.

### 3.5 K-th smallest pair distance

(Already in [16-sorting](../16-sorting/problems.md) P7.)

---

## 4. Aspects to know

- [x] Recognize the BS-on-answer pattern
- [x] Identify the monotone target
- [x] Write an efficient `feasible()`
- [x] BS on integers / on doubles
- [x] Common variants: ship capacity, time to complete, length to satisfy, distance threshold

This is the most-rated-1500–1800 contest pattern. After 20 problems with it, you'll spot it instantly.

---

**Next:** [problems.md](./problems.md), then [47-cp-patterns-tricks](../47-cp-patterns-tricks/).
