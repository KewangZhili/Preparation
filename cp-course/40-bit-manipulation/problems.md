# 40 — Bit Manipulation — Problems

---

## P1 — Single number (XOR all)

**Problem.** Every element appears twice except one. Find the unique.

```java
int single(int[] a) { int x = 0; for (int v : a) x ^= v; return x; }
```

---

## P2 — Two numbers appearing once (others twice)

**Problem.** Two distinct numbers appear once; rest twice. Find the two.

**Approach.** XOR all → `a ^ b`. Find any set bit (their differing position). Partition by that bit; XOR each side.

```java
int[] twoSingles(int[] a) {
    int xor = 0; for (int v : a) xor ^= v;
    int bit = xor & -xor;
    int x = 0, y = 0;
    for (int v : a) if ((v & bit) != 0) x ^= v; else y ^= v;
    return new int[]{x, y};
}
```

---

## P3 — Counting set bits in 1..n

**Approach.** For each bit b, count n's between 1 and n where bit b is set: `(n / (1 << (b+1))) * (1 << b) + max(0, (n % (1 << (b+1))) - (1 << b) + 1)`.

Or use an O(n) DP: `cnt[i] = cnt[i >> 1] + (i & 1)`.

LeetCode 338.

---

## P4 — Maximum XOR of two numbers in array (binary trie)

(In [10-tries](../10-tries/problems.md) P2.)

---

## P5 — Subset XOR sum

**Problem.** Sum over all subsets of their XOR.

**Approach (combinatorial).** For each bit `b`, count subsets where the XOR has bit `b` set. There's a closed form: `n * 2^(n-1)` if at least one element has bit `b` set; 0 otherwise. Sum bits weighted.

LeetCode 1863.

---

## Practice

- LeetCode 136, 137, 260, 191, 338, 421, 1239, 1863
- CF 1614A — Divan and a Store
- CF 1117C, 1097B (bitmask)
- CF 282E (binary trie)
- CF 706D (binary trie + multiset)

---

**Next:** [41-strings-z-kmp-hashing](../41-strings-z-kmp-hashing/)
