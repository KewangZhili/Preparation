# 47 — CP Patterns and Tricks

> A compendium of recurring tricks. Refer back constantly.

---

## 1. Pattern recognition by constraint size

| n | Algorithm |
|---|---|
| n ≤ 11 | n!, 2^n exhaustive |
| n ≤ 22 | 2^n DP, bitmask DP |
| n ≤ 40 | Meet in middle, 2^(n/2) |
| n ≤ 100 | O(n³): Floyd-Warshall, matrix chain DP |
| n ≤ 1000 | O(n²): standard DP, segment tree per query OK |
| n ≤ 10⁵ | O(n log n) or O(n √n) |
| n ≤ 10⁶ | O(n) or O(n log log n) (sieve) |
| n ≤ 10⁹ | O(log n) — closed-form, BS, math |
| n ≤ 10¹⁸ | O(1) — closed-form formula |

When a problem says "n ≤ 5000", DP with O(n²) states is plausible; O(n³) is borderline.

---

## 2. The "rated 1500–1800" classifier

Most CF Div2 D problems fall into ~12 categories:
- BS on the answer
- Greedy + sorting
- DP (1D, 2D, knapsack-flavored)
- Tree DP
- Two-pointer / sliding-window
- Number theory (gcd, mod, primes)
- Bitmask DP (n small)
- Graph BFS/DFS + invariant
- Constructive (output ANY valid solution)
- Bit manipulation puzzle
- Combinatorics + mod
- Segment tree / Fenwick

Train against this distribution. Module [48](../48-roadmap-1800/) gives a concrete plan.

---

## 3. Common implementation gotchas

### 3.1 Java
- `Arrays.sort(int[])` worst case O(n²); shuffle first.
- `HashMap` slow without salting (anti-hash); use `TreeMap` if scared.
- Recursion depth ≤ 10⁴; use iterative DFS for trees with n ≥ 10⁵.
- `StringBuilder` for output, never `System.out.println` per line.
- `long` for sums of `int[]` of size ≥ 10⁵ × value 10⁹.
- Avoid `Stream.of(...).mapToInt(...).sum()` in tight loops; manual for-loop is faster.

### 3.2 Rust
- `usize` for indices; cast `i32`/`i64` `as usize`.
- `Vec::sort_unstable` over `sort` when stability isn't needed.
- `read_to_string` once; tokenize once.
- `BufWriter` for output.
- Watch overflow: debug panics, release wraps. Use `i64` early.

---

## 4. The "ad-hoc / constructive" class

A surprisingly common Div2 B/C type: "output any valid answer satisfying these constraints". No standard algorithm — you reason about constraints, find a structure.

Approach:
1. Try small cases by hand.
2. Look for invariants (parity, sums, something modular).
3. Often the answer is "alternating", "sorted then reversed", "pair up extremes", "fill rows then columns", etc.

Don't dive into code. Spend 10 minutes thinking; the construction usually pops.

---

## 5. The "interactive" pattern (rare but worth knowing)

The judge prints back. Buffered output won't show; flush after each query:
```java
System.out.flush();
```

Or use `PrintWriter(System.out, true)` for autoflush.

For Rust, use `out.flush().unwrap()` after each query.

---

## 6. Tricky algorithms with one-line summary

- **Mo's algorithm**: offline range queries, O((n+q) √n) — sort queries by block.
- **Heavy-light decomposition (HLD)**: tree path queries via segment tree, O(log² n).
- **Centroid decomposition**: divide-and-conquer on trees.
- **Sqrt decomposition**: bucket the array into √n blocks, O(√n) per op.
- **Persistent data structures**: keep history; query past states.

These are 1900+ tools. Recognize the keyword.

---

## 7. Math identities worth memorizing

- `1 + 2 + ... + n = n(n+1)/2`
- `1² + 2² + ... + n² = n(n+1)(2n+1)/6`
- `1 + r + r² + ... + r^(n-1) = (r^n - 1) / (r - 1)` for `r ≠ 1`.
- Number of subsets of an n-set: `2^n`.
- nCk = nC(n-k); Pascal's identity nCk = (n-1)C(k-1) + (n-1)Ck.
- Catalan(n) = C(2n, n) / (n + 1).

---

## 8. Mental templates

When you see:
- "Sum / count for many ranges" → prefix sum / Fenwick / segment tree.
- "Answer changes when you add/remove an item" → DSU / sliding window.
- "Find smallest/largest X such that..." → BS on answer.
- "Connectivity offline" → DSU.
- "Connectivity online with deletions" → impossible cleanly; offline + DSU rollback.
- "Optimization with many (state) → next" → DP.
- "Pair / triplet enumeration" → sort + two pointers.
- "Substring matching" → KMP / Z / hashing.
- "Mod 1e9+7" → combinatorial / DP mod p.
- "n ≤ 20" → bitmask.
- "n ≤ 40" → meet in middle.

---

## 9. Try this — solve and reflect

Solve 5–10 CF problems rated 1500–1800. After each, write down which category it fell into. Keep a personal "patterns book". After 30 problems, you'll spot the pattern in 30 seconds.

---

**Next:** [48-roadmap-1800](../48-roadmap-1800/) — the day-by-day plan.
