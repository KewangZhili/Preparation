# 15 — Sparse Tables

> Goal: O(1) range queries for **idempotent** operations (min, max, gcd, AND, OR) on a **static** array. O(n log n) preprocessing.

---

## 1. The idea

For an idempotent operation `op` (one where `op(x, x) = x` — e.g. min, max, gcd), a range query `op(a[l..r])` can be answered in O(1) by combining two precomputed overlapping intervals of the largest power of 2 that fits.

Precompute `st[k][i]` = `op(a[i], a[i+1], ..., a[i + 2^k - 1])` for all valid `(k, i)`. O(n log n) time and space.

For query `[l, r]` (inclusive):
- Let `k = floor(log2(r - l + 1))`.
- Answer = `op(st[k][l], st[k][r - 2^k + 1])`.

The two intervals overlap, but `op` is idempotent → safe.

**Limitation**: doesn't support updates. For updates, use segment tree.

---

## 2. Java template (range minimum)

```java
class SparseMin {
    int[][] st;
    int[] log;

    SparseMin(int[] a) {
        int n = a.length;
        log = new int[n + 1];
        for (int i = 2; i <= n; i++) log[i] = log[i / 2] + 1;
        int K = log[n] + 1;
        st = new int[K][n];
        st[0] = a.clone();
        for (int k = 1; k < K; k++) {
            for (int i = 0; i + (1 << k) <= n; i++) {
                st[k][i] = Math.min(st[k-1][i], st[k-1][i + (1 << (k - 1))]);
            }
        }
    }
    int query(int l, int r) {                   // inclusive
        int k = log[r - l + 1];
        return Math.min(st[k][l], st[k][r - (1 << k) + 1]);
    }
}
```

Replace `Math.min` with `Math.max`, `gcd`, etc. as needed.

---

## 3. Rust template

```rust
struct SparseMin { st: Vec<Vec<i64>>, log: Vec<usize> }

impl SparseMin {
    fn new(a: &[i64]) -> Self {
        let n = a.len();
        let mut log = vec![0usize; n + 1];
        for i in 2..=n { log[i] = log[i / 2] + 1; }
        let k = log[n] + 1;
        let mut st: Vec<Vec<i64>> = vec![vec![0; n]; k];
        st[0] = a.to_vec();
        for j in 1..k {
            for i in 0..=n.saturating_sub(1usize << j) {
                st[j][i] = st[j-1][i].min(st[j-1][i + (1 << (j - 1))]);
            }
        }
        Self { st, log }
    }
    fn query(&self, l: usize, r: usize) -> i64 {
        let k = self.log[r - l + 1];
        self.st[k][l].min(self.st[k][r + 1 - (1 << k)])
    }
}
```

---

## 4. Use cases

- **RMQ (range min/max)** on static arrays.
- **GCD over a range** — useful in number-theoretic problems.
- **AND / OR over a range** — bit-manipulation problems where the OR/AND of a range is asked.

For non-idempotent operations like sum, sparse table doesn't work directly (overlap would double-count). Use segment tree or BIT.

---

## 5. RMQ → LCA in O(1)

A classical use: by Euler-touring a tree, LCA(u, v) = the minimum-depth node in the Euler tour between the first occurrences of u and v. RMQ via sparse table → O(1) LCA.

Module [37-lca-binary-lifting](../37-lca-binary-lifting/) covers binary lifting (alternative O(log n) LCA), which is more flexible.

---

## 6. Aspects to know

- [x] Sparse table build O(n log n)
- [x] O(1) idempotent range query
- [x] Use for RMQ, GCD, OR, AND
- [x] When **not** to use (updates, sum)
- [x] Disjoint sparse table (for non-idempotent, more advanced)

---

**Next:** [problems.md](./problems.md), then [16-sorting](../16-sorting/).
