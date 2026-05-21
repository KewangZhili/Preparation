# 14 — Fenwick Trees (BIT, Binary Indexed Trees)

> Goal: O(log n) point update + prefix sum on a 1D array, with **half** the memory and **half** the constant factor of a segment tree. Smaller, faster, less general.

---

## 1. The structure

Fenwick tree maintains an array `bit[1..n]` (1-indexed) such that:
- `update(i, delta)`: add `delta` to position `i`. O(log n).
- `query(i)`: prefix sum `a[1] + a[2] + ... + a[i]`. O(log n).
- Range sum `[l, r]` = `query(r) - query(l-1)`.

The clever bit: `i & -i` extracts the lowest set bit of `i`, which is how the tree navigates.

---

## 2. Java template

```java
class BIT {
    int n;
    long[] bit;

    BIT(int n) { this.n = n; bit = new long[n + 2]; }

    void update(int i, long delta) {                // 1-indexed
        for (; i <= n; i += i & -i) bit[i] += delta;
    }
    long query(int i) {                              // prefix sum up to i, 1-indexed
        long s = 0;
        for (; i > 0; i -= i & -i) s += bit[i];
        return s;
    }
    long range(int l, int r) { return query(r) - query(l - 1); }    // [l, r] 1-indexed
}
```

For 0-indexed arrays, just shift: `update(i+1, ...)`, `range(l+1, r+1)`.

---

## 3. Rust template

```rust
struct Bit { n: usize, t: Vec<i64> }

impl Bit {
    fn new(n: usize) -> Self { Self { n, t: vec![0; n + 2] } }
    fn update(&mut self, mut i: usize, delta: i64) {
        while i <= self.n { self.t[i] += delta; i += i & i.wrapping_neg(); }
    }
    fn query(&self, mut i: usize) -> i64 {
        let mut s = 0i64;
        while i > 0 { s += self.t[i]; i &= i - 1; }
        s
    }
    fn range(&self, l: usize, r: usize) -> i64 { self.query(r) - self.query(l - 1) }
}
```

`i & i.wrapping_neg()` is Rust's clean way to write `i & -i` (Rust `usize` has no negation, but this works via wrapping).

---

## 4. Range update, point query

Classic BIT does point-update / range-query. To do **range-update / point-query**, use the *difference-array* trick: `update(l, v); update(r+1, -v);`. Then `query(i)` returns `a[i]` (the value at `i` after all updates).

```java
BIT bit = new BIT(n);
void rangeAdd(int l, int r, long v) { bit.update(l, v); bit.update(r + 1, -v); }
long pointQuery(int i) { return bit.query(i); }
```

---

## 5. Range update + range sum (with two BITs)

Maintain two BITs `B1` and `B2`. For range update `[l, r] += v`:
```java
B1.update(l, v); B1.update(r+1, -v);
B2.update(l, (long)v * (l - 1)); B2.update(r+1, -(long)v * r);
```

Prefix sum:
```java
long prefSum(int i) { return B1.query(i) * i - B2.query(i); }
long rangeSum(int l, int r) { return prefSum(r) - prefSum(l - 1); }
```

This gives range-update + range-sum in O(log n) per op with 2 × Fenwick. Often simpler than lazy segtree for this specific case.

---

## 6. 2D BIT

For an `R × C` matrix with point updates + rectangle queries:
```java
long[][] bit = new long[R + 2][C + 2];
void update(int r, int c, long v) {
    for (int i = r; i <= R; i += i & -i)
        for (int j = c; j <= C; j += j & -j)
            bit[i][j] += v;
}
long query(int r, int c) {
    long s = 0;
    for (int i = r; i > 0; i -= i & -i)
        for (int j = c; j > 0; j -= j & -j)
            s += bit[i][j];
    return s;
}
long rect(int r1, int c1, int r2, int c2) {
    return query(r2, c2) - query(r1 - 1, c2) - query(r2, c1 - 1) + query(r1 - 1, c1 - 1);
}
```

---

## 7. BIT walk — k-th element

For a BIT that stores frequency counts, you can find the smallest `i` such that `prefix(i) ≥ k` in O(log n):

```java
int kth(int k) {
    int pos = 0;
    int log = 31 - Integer.numberOfLeadingZeros(n);
    for (int p = 1 << log; p > 0; p >>= 1) {
        if (pos + p <= n && bit[pos + p] < k) { pos += p; k -= bit[pos]; }
    }
    return pos + 1;
}
```

This is the BIT analog of segment-tree-walk. Used for "k-th smallest in dynamic multiset" where coordinates are compressed.

---

## 8. Aspects to know

- [x] Point-update / prefix-sum BIT
- [x] Range-update / point-query (diff trick)
- [x] Range-update / range-sum (two BITs)
- [x] 2D BIT
- [x] BIT walk (k-th element)
- [x] Coordinate compression + BIT for count-pairs/inversions
- [x] When to choose BIT vs segment tree (commutative + invertible → BIT works)

---

**Next:** [problems.md](./problems.md), then [15-sparse-tables](../15-sparse-tables/).
