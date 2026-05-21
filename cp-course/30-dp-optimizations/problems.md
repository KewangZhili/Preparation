# 30 — DP Optimizations — Problems

These are largely 1800–2200 rated. Don't dive deep until comfortable with the basic DP modules.

---

## P1 — Subset sum with BitSet

**Problem.** Subset sum DP with `n` up to 5000, target up to 10^4. Classic `dp[w]` boolean.

```java
BitSet dp = new BitSet(target + 1);
dp.set(0);
for (int x : a) {
    BitSet shifted = (BitSet) dp.clone();
    // shift left by x
    long[] words = shifted.toLongArray();
    // ... shift words by x bits, then convert back ...
    BitSet shiftedBs = shiftLeft(shifted, x);
    dp.or(shiftedBs);
}
```

Or use a hand-rolled `long[]` bitset:
```java
long[] dp = new long[(target + 64) / 64];
dp[0] = 1;
for (int x : a) {
    int wordShift = x / 64, bitShift = x % 64;
    long[] sh = new long[dp.length];
    for (int i = dp.length - 1; i >= wordShift; i--) {
        sh[i] = dp[i - wordShift] << bitShift;
        if (bitShift > 0 && i - wordShift - 1 >= 0)
            sh[i] |= dp[i - wordShift - 1] >>> (64 - bitShift);
    }
    for (int i = 0; i < dp.length; i++) dp[i] |= sh[i];
}
```

Used in CF 1208F-style problems where boolean DP would be O(n·target) but bitset is /64 faster.

---

## Practice

- CF 1408 — bitset DP
- CF 660E (or D) — optimization
- AtCoder Educational DP Contest L (Deque), M (Candies, sliding window with prefix-sum DP)
- CF 1077F2 — Pictures with Kittens (deque DP)

---

**Next:** [31-graph-traversal](../31-graph-traversal/)
