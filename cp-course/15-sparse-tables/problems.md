# 15 — Sparse Tables — Problems

---

## P1 — Static range minimum / maximum

(See README — direct application.)

---

## P2 — Range GCD on a static array

```java
class SparseGcd {
    long[][] st;
    int[] log;
    SparseGcd(long[] a) {
        int n = a.length;
        log = new int[n + 1];
        for (int i = 2; i <= n; i++) log[i] = log[i / 2] + 1;
        int K = log[n] + 1;
        st = new long[K][n];
        st[0] = a.clone();
        for (int k = 1; k < K; k++)
            for (int i = 0; i + (1 << k) <= n; i++)
                st[k][i] = gcd(st[k-1][i], st[k-1][i + (1 << (k-1))]);
    }
    long gcd(long a, long b) { while (b != 0) { long t = a % b; a = b; b = t; } return a; }
    long query(int l, int r) {
        int k = log[r - l + 1];
        return gcd(st[k][l], st[k][r - (1 << k) + 1]);
    }
}
```

CF problems frequently combine "range GCD" with "find shortest subarray with given GCD" via two-pointer + sparse table.

---

## P3 — Number of subarrays with gcd = K (sparse + two pointers)

**Approach.** For each starting `l`, the gcd of `[l, r]` is non-increasing as `r` grows. Use binary search (or two-pointer) on `r` for each `l` to find the segment where gcd equals exactly `k`.

(Sparse table answers `gcd(a[l..r])` in O(1).)

CF 992D, CF 475D — Touchstone problems for this technique.

---

## P4 — Range-OR queries

Same skeleton, replace operation with `|`.

```java
st[k][i] = st[k-1][i] | st[k-1][i + (1 << (k-1))];
long query(int l, int r) {
    int k = log[r - l + 1];
    return st[k][l] | st[k][r - (1 << k) + 1];
}
```

---

## Practice list

- CF 514D — R2D2 and Droid Army (binary search + sparse table)
- CF 475D — CGCDSSQ
- CF 1187D — Subarrays' GCDs
- CF 803G, CF 1108D
- AtCoder ABC 254F — Rectangle GCD (2D RMQ kind)

---

**Next:** [16-sorting](../16-sorting/)
