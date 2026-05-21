# 30 — DP Optimizations

> Goal: when O(n²) DP is too slow, here are the techniques. Most are above 1800-rating territory but recognize them.

---

## 1. Convex Hull Trick (CHT)

For DP transitions of the form `dp[i] = min(dp[j] + b[j] * a[i])` where `b[j]` is monotone in `j`, you can maintain a *Li Chao tree* or *convex hull of lines* for O(log n) per query — total O(n log n).

For monotone queries (e.g., `a[i]` also monotone), use a deque for amortized O(1) — total O(n).

Recognize: linear-in-`a[i]` cost terms.

Used in: knapsack-with-cost-divisions, building optimization problems.

Above 1800; recognize the form.

---

## 2. Knuth's Optimization

For DP `dp[l][r] = min(dp[l][k] + dp[k+1][r]) + cost(l, r)` where the optimal `k` is monotone, you can reduce O(n³) to O(n²).

Used for matrix-chain-style problems with monotone splits.

---

## 3. Divide and Conquer Optimization

For `dp[i][j] = min(dp[i-1][k] + cost(k, j))` where `opt(i, j)` (the optimal k) is monotone non-decreasing in `j`, you can compute one row of `dp` in O(n log n) instead of O(n²).

Total O(n² log n) for `n` rows.

Used in some "divide into k groups" problems.

---

## 4. SOS DP (Sum Over Subsets)

(Already in [27-dp-bitmask](../27-dp-bitmask/).)

For each mask, compute `f(mask) = sum over s subset of mask of g(s)`. O(n · 2^n).

---

## 5. Bitset acceleration

For boolean DPs (e.g., subset sum, certain reachability), encode the DP layer as a `BitSet` (Java) or `Vec<u64>` (Rust) and use bitwise operations.

Java has `BitSet` — supports `or`, `and`, `xor`, `set`, `shift` (since Java 9 via `valueOf` etc.).

```java
BitSet dp = new BitSet(MAX);
dp.set(0);
for (int x : a) {
    BitSet shifted = (BitSet) dp.clone();
    // logical shift: convert to long[], shift, back
    // ... or use manipulation
}
```

In Rust, `bit_vec` crate or hand-rolled `Vec<u64>` with shift.

Speedup: ~64×. Used in subset-sum-like problems with `n = 1000+`.

---

## 6. Slope Trick

For DPs where you maintain a convex piecewise-linear function and apply transformations (shift, clip, add abs), slope trick uses two priority queues. O((n + m) log n).

Used in: minimum sum of |a[i] - b[i]| with constraints.

Above 1800; recognize the keyword.

---

## 7. Monotone Queue Optimization

When DP transition is `dp[i] = min(dp[j] + cost(i, j))` over a sliding window of `j`, use monotonic deque for O(n).

Standard technique. Used in CF problems frequently.

---

## 8. Aspects to know

- [x] Recognize DP forms that allow optimization
- [x] CHT — for linear cost
- [x] Knuth's optimization — for monotone split
- [x] D&C optimization — for monotone opt
- [x] SOS DP — for subset-aggregate
- [x] BitSet acceleration — for boolean DPs
- [x] Monotone queue — for windowed transitions

You won't write all of these. **Internalize the forms** so when you hit them, you know there's a technique.

---

**Next:** [problems.md](./problems.md), then [31-graph-traversal](../31-graph-traversal/).
