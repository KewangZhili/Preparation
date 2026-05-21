# 13 — Segment Trees

> Goal: O(log n) per query and update on associative operations over arrays. The most general range-query data structure. Comes with **lazy propagation** for range updates.

---

## 1. What it does

For an array `a[0..n)` and an associative operation `op` (sum, min, max, gcd, xor, ...), a segment tree supports:

- **Point update**: `a[i] = x`. O(log n).
- **Range update** (with lazy): `op_apply(a[l..r], x)`. O(log n).
- **Range query**: `op-fold(a[l..r])`. O(log n).
- **Build**: O(n).

Memory: **4n** nodes is enough (some implementations use 2n via "iterative" form).

---

## 2. Recursive segment tree (sum, point update + range query)

The standard implementation:

```java
class SegTree {
    int n;
    long[] tree;

    SegTree(long[] a) {
        n = a.length;
        tree = new long[4 * n];
        build(1, 0, n - 1, a);
    }
    void build(int node, int l, int r, long[] a) {
        if (l == r) { tree[node] = a[l]; return; }
        int m = (l + r) >>> 1;
        build(2*node, l, m, a);
        build(2*node+1, m+1, r, a);
        tree[node] = tree[2*node] + tree[2*node+1];
    }
    void update(int idx, long val) { update(1, 0, n-1, idx, val); }
    void update(int node, int l, int r, int idx, long val) {
        if (l == r) { tree[node] = val; return; }
        int m = (l + r) >>> 1;
        if (idx <= m) update(2*node, l, m, idx, val);
        else update(2*node+1, m+1, r, idx, val);
        tree[node] = tree[2*node] + tree[2*node+1];
    }
    long query(int ql, int qr) { return query(1, 0, n-1, ql, qr); }
    long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return tree[node];
        int m = (l + r) >>> 1;
        return query(2*node, l, m, ql, qr) + query(2*node+1, m+1, r, ql, qr);
    }
}
```

Substitute the operation:
- Sum → `+`, identity 0.
- Max → `Math.max`, identity `Long.MIN_VALUE`.
- Min → identity `Long.MAX_VALUE`.
- GCD → identity 0.
- XOR → `^`, identity 0.

---

## 3. Rust segment tree

```rust
struct SegTree { n: usize, t: Vec<i64> }

impl SegTree {
    fn new(a: &[i64]) -> Self {
        let n = a.len();
        let mut s = Self { n, t: vec![0; 4 * n] };
        s.build(1, 0, n - 1, a);
        s
    }
    fn build(&mut self, node: usize, l: usize, r: usize, a: &[i64]) {
        if l == r { self.t[node] = a[l]; return; }
        let m = (l + r) / 2;
        self.build(2*node, l, m, a);
        self.build(2*node+1, m+1, r, a);
        self.t[node] = self.t[2*node] + self.t[2*node+1];
    }
    fn update(&mut self, idx: usize, val: i64) { let n = self.n; self.upd(1, 0, n-1, idx, val); }
    fn upd(&mut self, node: usize, l: usize, r: usize, idx: usize, val: i64) {
        if l == r { self.t[node] = val; return; }
        let m = (l + r) / 2;
        if idx <= m { self.upd(2*node, l, m, idx, val); }
        else { self.upd(2*node+1, m+1, r, idx, val); }
        self.t[node] = self.t[2*node] + self.t[2*node+1];
    }
    fn query(&self, ql: usize, qr: usize) -> i64 { let n = self.n; self.qr(1, 0, n-1, ql, qr) }
    fn qr(&self, node: usize, l: usize, r: usize, ql: usize, qr: usize) -> i64 {
        if qr < l || r < ql { return 0; }
        if ql <= l && r <= qr { return self.t[node]; }
        let m = (l + r) / 2;
        self.qr(2*node, l, m, ql, qr) + self.qr(2*node+1, m+1, r, ql, qr)
    }
}
```

---

## 4. Lazy propagation — range update + range query

For range *updates* (e.g., "add `v` to `a[l..r]`"), naive update is O(n) per. Lazy propagation defers the work; each node carries pending updates that are pushed down when needed.

Skeleton (range add, range sum):

```java
class LazySeg {
    int n;
    long[] tree, lazy;

    LazySeg(int n) { this.n = n; tree = new long[4*n]; lazy = new long[4*n]; }

    void push(int node, int l, int r) {
        if (lazy[node] != 0) {
            int m = (l + r) >>> 1;
            tree[2*node]   += lazy[node] * (m - l + 1);
            lazy[2*node]   += lazy[node];
            tree[2*node+1] += lazy[node] * (r - m);
            lazy[2*node+1] += lazy[node];
            lazy[node] = 0;
        }
    }

    void update(int ql, int qr, long val) { update(1, 0, n-1, ql, qr, val); }
    void update(int node, int l, int r, int ql, int qr, long val) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) {
            tree[node] += val * (r - l + 1);
            lazy[node] += val;
            return;
        }
        push(node, l, r);
        int m = (l + r) >>> 1;
        update(2*node, l, m, ql, qr, val);
        update(2*node+1, m+1, r, ql, qr, val);
        tree[node] = tree[2*node] + tree[2*node+1];
    }
    long query(int ql, int qr) { return query(1, 0, n-1, ql, qr); }
    long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return tree[node];
        push(node, l, r);
        int m = (l + r) >>> 1;
        return query(2*node, l, m, ql, qr) + query(2*node+1, m+1, r, ql, qr);
    }
}
```

For different update/query types (range assign + range max, range add + range min, etc.), the structure is the same; you change `push`, `update` aggregator, identity.

---

## 5. Iterative segment tree (faster, simpler)

For "point update + range query" you can write a 2n-array iterative segtree. Faster constant; avoids recursion. Used in fast templates:

```java
class IterSeg {
    int n;
    long[] t;
    IterSeg(int n) { this.n = n; t = new long[2*n]; }

    void update(int i, long val) {
        for (t[i += n] = val; i > 1; i >>= 1) t[i >> 1] = t[i] + t[i ^ 1];
    }
    long query(int l, int r) {            // [l, r)
        long res = 0;
        for (l += n, r += n; l < r; l >>= 1, r >>= 1) {
            if ((l & 1) == 1) res += t[l++];
            if ((r & 1) == 1) res += t[--r];
        }
        return res;
    }
}
```

5–10× faster than recursive. Doesn't easily support lazy. Use for point-update-range-query problems with tight constraints.

---

## 6. When to use segment tree vs Fenwick vs Sparse table

| Need | Tool |
|---|---|
| Point update + range sum | Fenwick (smaller, faster) |
| Point update + range min/max | Segment tree |
| Range update + range query | Lazy segment tree (or 2× Fenwick for some specific kinds) |
| Static range min/max (no updates) | Sparse table O(1) query |
| Range XOR/sum updates only | Difference array if no online queries |

---

## 7. Aspects to know

- [x] Build O(n)
- [x] Point update + range query O(log n)
- [x] Range update + range query with lazy O(log n)
- [x] Iterative form (faster, simpler for point-update)
- [x] Walk on segment tree: "find smallest index with prefix-sum ≥ x" in O(log n)
- [x] Persistent segment tree (advanced)
- [x] Merge-sort tree, segment tree of vectors (advanced)
- [x] Segment tree on coordinate-compressed values

---

**Next:** [problems.md](./problems.md), then [14-fenwick-trees](../14-fenwick-trees/).
