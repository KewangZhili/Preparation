# 13 — Segment Trees — Problems

---

## P1 — Range sum, point update

(Standard segtree from README. Sample input handler:)

```java
int n = ni();
long[] a = new long[n];
for (int i = 0; i < n; i++) a[i] = nl();
SegTree st = new SegTree(a);

int q = ni();
while (q-- > 0) {
    int t = ni();
    if (t == 1) {
        int i = ni() - 1; long v = nl();
        st.update(i, v);
    } else {
        int l = ni() - 1, r = ni() - 1;
        out.append(st.query(l, r)).append('\n');
    }
}
```

---

## P2 — Range minimum, point update

Replace `+` with `Math.min`, identity = `Long.MAX_VALUE`. Same skeleton.

---

## P3 — Range add update, range sum query (lazy)

See README.

CF problem: 52C — Circular RMQ.

---

## P4 — K-th element with point updates (segment tree walk)

**Problem.** Maintain a multiset of integers in [0, N). Support insert / delete / "k-th smallest element".

**Approach.** Segment tree over [0, N) storing count of each value. To find k-th, walk down the tree: if left subtree's count ≥ k, go left; else subtract and go right.

```java
class CntSeg {
    int n; int[] t;
    CntSeg(int n) { this.n = n; t = new int[4*n]; }
    void add(int i, int delta) { add(1, 0, n-1, i, delta); }
    void add(int node, int l, int r, int i, int delta) {
        if (l == r) { t[node] += delta; return; }
        int m = (l + r) >>> 1;
        if (i <= m) add(2*node, l, m, i, delta);
        else add(2*node+1, m+1, r, i, delta);
        t[node] = t[2*node] + t[2*node+1];
    }
    int kth(int k) { return kth(1, 0, n-1, k); }
    int kth(int node, int l, int r, int k) {
        if (l == r) return l;
        int m = (l + r) >>> 1;
        if (t[2*node] >= k) return kth(2*node, l, m, k);
        else return kth(2*node+1, m+1, r, k - t[2*node]);
    }
}
```

A canonical "segment tree walk" pattern. Common in problems where you maintain a multiset and answer order-statistic queries — Java's `TreeSet` doesn't support this in O(log n), so segtree is the way.

---

## P5 — Inversions count with segtree (alternate to merge sort)

Process from right to left; at each `a[i]`, count how many already-inserted elements are smaller than `a[i]`. Insert `a[i]`. Use coordinate compression first.

```java
// after compression, a[i] in [0, n)
CntSeg seg = new CntSeg(n);
long inv = 0;
for (int i = n - 1; i >= 0; i--) {
    if (a[i] > 0) inv += seg.queryRange(0, a[i] - 1);
    seg.add(a[i], 1);
}
```

(`queryRange` is the standard sum query.)

---

## P6 — Range XOR + point update

Same as range sum with XOR as the operation, identity = 0.

CF: 242E — XOR on Segment.

---

## Practice

- CF 52C — Circular RMQ
- CF 295A — Greg and Array (lazy + diff array)
- CF 877E — Danil and a Part-time Job (subtree XOR — Euler tour + segtree)
- CF 380C — Sereja and Brackets (segtree with custom merge)
- CF 1295E — Permutation Separation
- LC 307, 315, 327
- AtCoder Library Practice — `B - Fenwick Tree`, `J - Segment Tree`, `K - Range Affine Range Sum`

---

**Next:** [14-fenwick-trees](../14-fenwick-trees/)
