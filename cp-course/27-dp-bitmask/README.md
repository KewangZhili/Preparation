# 27 — Bitmask DP

> Goal: solve "subset of items" problems in O(2^n · n). Works for n ≤ ~20–22.

---

## 1. The setup

Encode a subset of `{0, 1, ..., n-1}` as an `int` bitmask. Bit `i` set ↔ item `i` in subset.

State: `dp[mask]`. Iterate over masks in increasing order. Transitions consider adding one more item.

For `n = 20`: `2^20 ≈ 10^6` states, comfortable.
For `n = 22`: `2^22 ≈ 4 * 10^6` states, tight in Java but doable.
For `n = 24+`: need DP optimizations (SOS DP, profile DP, meet-in-the-middle).

---

## 2. Bit operations cheat sheet

```java
mask | (1 << i)        // set bit i
mask & ~(1 << i)       // clear bit i
mask ^ (1 << i)        // toggle bit i
(mask >> i) & 1        // get bit i
Integer.bitCount(mask)  // popcount
Integer.numberOfTrailingZeros(mask)  // lowest set bit's index

// iterate over subsets of mask
for (int s = mask; s > 0; s = (s - 1) & mask) ...
```

The "iterate subsets of mask" trick is O(3^n) total across all masks (geometric).

---

## 3. Travelling Salesman Problem (TSP)

Find the shortest Hamiltonian cycle starting from vertex 0.

State: `(mask, u)` = visited set is `mask`, currently at `u`.
Value: min cost to reach `u` having visited exactly `mask`.

```java
long[][] dp = new long[1 << n][n];
for (long[] row : dp) Arrays.fill(row, Long.MAX_VALUE / 2);
dp[1][0] = 0;       // start at vertex 0, mask = {0}

for (int mask = 1; mask < (1 << n); mask++) {
    if ((mask & 1) == 0) continue;
    for (int u = 0; u < n; u++) {
        if ((mask & (1 << u)) == 0 || dp[mask][u] >= Long.MAX_VALUE / 2) continue;
        for (int v = 0; v < n; v++) {
            if ((mask & (1 << v)) != 0) continue;
            int newMask = mask | (1 << v);
            dp[newMask][v] = Math.min(dp[newMask][v], dp[mask][u] + dist[u][v]);
        }
    }
}

long best = Long.MAX_VALUE;
for (int u = 1; u < n; u++) best = Math.min(best, dp[(1 << n) - 1][u] + dist[u][0]);
```

O(2^n · n²). For n = 18, that's ~10^7 — fits.

---

## 4. Assignment problem (with bitmask)

**Problem.** N people, N jobs. `cost[i][j]` = cost of person `i` doing job `j`. Each person does one job, each job done by one person. Minimize total cost.

State: `(i, mask)` = first `i` people assigned; mask = set of jobs taken.
Reduction: `i = popcount(mask)` — only mask matters.

```java
int n = cost.length;
long[] dp = new long[1 << n];
Arrays.fill(dp, Long.MAX_VALUE / 2);
dp[0] = 0;
for (int mask = 0; mask < (1 << n); mask++) {
    int i = Integer.bitCount(mask);
    if (i == n) continue;
    for (int j = 0; j < n; j++) {
        if ((mask & (1 << j)) != 0) continue;
        dp[mask | (1 << j)] = Math.min(dp[mask | (1 << j)], dp[mask] + cost[i][j]);
    }
}
return dp[(1 << n) - 1];
```

O(2^n · n).

(For n > 20, use the Hungarian algorithm, O(n³).)

---

## 5. Iterate over subsets of a mask (the 3^n trick)

For DPs where you partition a subset:

```java
for (int mask = 0; mask < (1 << n); mask++) {
    for (int s = mask; s > 0; s = (s - 1) & mask) {
        // s is a non-empty subset of mask
        // mask ^ s is the complement subset
    }
}
```

Total work: O(3^n). For n = 17, that's ~10^8 — tight.

Used for "split a subset into two parts" DPs (e.g. min-cost partition).

---

## 6. Bitmask + position DP

When the state involves a position AND a small subset:

```java
dp[i][mask] = ...
```

E.g., "fill a 2D grid row by row, where each row's filled cells form a bitmask". This is **profile DP**, common for tilings.

---

## 7. Common bitmask DP problems

- TSP
- Assignment problem
- Min hamiltonian path
- Subset sum partitions
- Tiling 2×N grid (with profile)
- Coloring graphs with few colors
- Set cover (small universe)

---

## 8. Aspects to know

- [x] Bit operations
- [x] Iterate over subsets of a mask
- [x] TSP via bitmask DP
- [x] Assignment problem
- [x] Profile DP for tilings
- [x] SOS DP (Sum Over Subsets) — for "for each mask, sum over its submasks" in O(n · 2^n)
- [x] Bitmask compression for state limits

---

**Next:** [problems.md](./problems.md), then [28-dp-digit](../28-dp-digit/).
