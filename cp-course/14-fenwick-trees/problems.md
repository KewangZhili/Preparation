# 14 — Fenwick Trees — Problems

---

## P1 — Point update + range sum

(See README.)

---

## P2 — Count inversions

**Approach.** Compress values to `[1, n]`. Walk left-to-right; for each `a[i]`, the inversions it contributes are `i - prefSum(a[i])` (number of earlier elements that are > `a[i]`). Add `a[i]` to BIT.

```java
// a[] already compressed to 1..n
BIT bit = new BIT(n);
long inv = 0;
for (int i = 0; i < n; i++) {
    inv += i - bit.query(a[i]);
    bit.update(a[i], 1);
}
```

---

## P3 — Number of smaller elements after self

**Problem.** For each `i`, count how many `j > i` have `a[j] < a[i]`.

**Approach.** Compress, scan right-to-left. For each `a[i]`, the answer is `prefSum(a[i] - 1)`. Add `a[i]` to BIT.

```java
int[] ans = new int[n];
BIT bit = new BIT(maxVal);
for (int i = n - 1; i >= 0; i--) {
    ans[i] = (int) bit.query(a[i] - 1);
    bit.update(a[i], 1);
}
```

---

## P4 — Range update, point query (e.g., add v to a[l..r] then later read a[i])

```java
BIT b = new BIT(n);
b.update(l, v); b.update(r + 1, -v);
long val = b.query(i);
```

---

## P5 — Range update, range sum

(See README — two BITs.)

---

## P6 — 2D rectangle sum with point updates

(See README.)

LeetCode 308: Range Sum Query 2D - Mutable.

---

## Practice list

- LeetCode 307 (range sum query — mutable), 315 (count of smaller numbers after self), 327, 493
- CF 459D — Pashmak and Parmida's Problem (BIT)
- CF 12D — Ball (BIT)
- CF 1311F — Moving Points (BIT)
- CF 61E — Enemy is weak (count i<j<k with a[i]>a[j]>a[k] — two BITs)
- AtCoder ABC 174F (two BITs / segment tree)

---

**Next:** [15-sparse-tables](../15-sparse-tables/)
