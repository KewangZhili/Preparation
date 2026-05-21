# 24 — DP Introduction — Problems

---

## P1 — Fibonacci (memoized + iterative)

```java
long fib(int n) {
    long[] dp = new long[n + 2];
    dp[0] = 0; dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}
```

```rust
fn fib(n: usize) -> u64 {
    let mut dp = vec![0u64; n + 2];
    dp[1] = 1;
    for i in 2..=n { dp[i] = dp[i-1] + dp[i-2]; }
    dp[n]
}
```

---

## P2 — Climbing stairs

```java
int climb(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) { int c = a + b; a = b; b = c; }
    return b;
}
```

---

## P3 — House robber

(Already in [01-arrays](../01-arrays/problems.md) P13.)

```java
long rob(long[] a) {
    long p2 = 0, p1 = 0;
    for (long x : a) { long cur = Math.max(p1, p2 + x); p2 = p1; p1 = cur; }
    return p1;
}
```

---

## P4 — Coin change (min coins)

**Problem.** Coins (unlimited supply), target amount. Min coins to make amount, or -1.

```java
int coinChange(int[] coins, int amount) {
    int INF = Integer.MAX_VALUE / 2;
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, INF);
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins)
            if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] >= INF ? -1 : dp[amount];
}
```

---

## P5 — Coin change II (number of ways)

**Problem.** Same coins; count ways to make `amount`.

```java
long change(int amount, int[] coins) {
    long[] dp = new long[amount + 1];
    dp[0] = 1;
    for (int c : coins)
        for (int a = c; a <= amount; a++)
            dp[a] += dp[a - c];
    return dp[amount];
}
```

The order matters: outer loop on coins (then amounts) counts *combinations* (unordered). Swapping orders gives *permutations*.

---

## P6 — 0/1 knapsack

**Problem.** N items with weight `w[i]`, value `v[i]`. Capacity W. Take subset, max value.

```java
long knapsack(int[] w, int[] v, int W) {
    long[] dp = new long[W + 1];
    for (int i = 0; i < w.length; i++) {
        for (int c = W; c >= w[i]; c--) {
            dp[c] = Math.max(dp[c], dp[c - w[i]] + v[i]);
        }
    }
    return dp[W];
}
```

The reverse inner loop is critical: ensures each item is considered at most once. Forward iteration counts repetitions (= unbounded knapsack).

---

## P7 — Longest increasing subsequence (O(n²))

```java
int lis(int[] a) {
    int n = a.length;
    int[] dp = new int[n];
    int best = 0;
    for (int i = 0; i < n; i++) {
        dp[i] = 1;
        for (int j = 0; j < i; j++)
            if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        best = Math.max(best, dp[i]);
    }
    return best;
}
```

For O(n log n), patience sorting:
```java
int lisFast(int[] a) {
    int[] tails = new int[a.length];
    int sz = 0;
    for (int x : a) {
        int lo = 0, hi = sz;
        while (lo < hi) {
            int m = (lo + hi) / 2;
            if (tails[m] < x) lo = m + 1; else hi = m;
        }
        tails[lo] = x;
        if (lo == sz) sz++;
    }
    return sz;
}
```

(The `tails` array isn't a real subsequence, just lengths. For non-strict, change `<` to `<=`.)

---

## P8 — Min path sum (grid)

**Problem.** Grid `m[R][C]`. Start at top-left, end at bottom-right, can only move right/down. Find min sum of cells along path.

```java
int minPathSum(int[][] m) {
    int R = m.length, C = m[0].length;
    int[][] dp = new int[R][C];
    dp[0][0] = m[0][0];
    for (int c = 1; c < C; c++) dp[0][c] = dp[0][c-1] + m[0][c];
    for (int r = 1; r < R; r++) dp[r][0] = dp[r-1][0] + m[r][0];
    for (int r = 1; r < R; r++)
        for (int c = 1; c < C; c++)
            dp[r][c] = m[r][c] + Math.min(dp[r-1][c], dp[r][c-1]);
    return dp[R-1][C-1];
}
```

---

## Practice

- LeetCode 70, 198, 213 (rob II), 322, 518, 300, 64, 62, 63
- CF 1A — Theatre Square (formula)
- CF 1006A, 1216C, 1140A
- CF Edu DP — atcoder.jp's "Educational DP Contest"

---

**Next:** [25-dp-classical](../25-dp-classical/)
