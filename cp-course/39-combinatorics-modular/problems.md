# 39 — Combinatorics — Problems

---

## P1 — nCr mod p (precomputed)

(See [38](../38-number-theory/) and README.)

---

## P2 — Number of unique BSTs (Catalan)

(See [25](../25-dp-classical/problems.md) P7.)

---

## P3 — Stars and bars

**Problem.** Number of ways to write `n` as a sum of `k` non-negative integers (in order) = `C(n + k - 1, k - 1)`.

---

## P4 — Inclusion-exclusion: derangements

**Problem.** Count permutations of `1..n` with no fixed points.

```java
long derangements(int n, long mod) {
    long[] d = new long[n + 1];
    d[0] = 1;
    if (n >= 1) d[1] = 0;
    for (int i = 2; i <= n; i++) d[i] = (i - 1) * (d[i-1] + d[i-2]) % mod;
    return d[n];
}
```

---

## P5 — Matrix exponentiation for Fibonacci mod p

```java
long[][] mul(long[][] A, long[][] B, long mod) {
    int n = A.length;
    long[][] C = new long[n][n];
    for (int i = 0; i < n; i++)
        for (int k = 0; k < n; k++) if (A[i][k] != 0)
            for (int j = 0; j < n; j++)
                C[i][j] = (C[i][j] + A[i][k] * B[k][j]) % mod;
    return C;
}
long[][] matpow(long[][] A, long p, long mod) {
    int n = A.length;
    long[][] R = new long[n][n];
    for (int i = 0; i < n; i++) R[i][i] = 1;
    while (p > 0) {
        if ((p & 1) == 1) R = mul(R, A, mod);
        A = mul(A, A, mod);
        p >>= 1;
    }
    return R;
}
long fib(long n, long mod) {
    long[][] M = {{1, 1}, {1, 0}};
    long[][] R = matpow(M, n, mod);
    return R[0][1];
}
```

---

## Practice

- CF 1216E — Numerical Sequence (combinatorial / closed-form)
- CF 615A / B — Bulbs / Music in Car
- CF 459C — Pashmak and Buses (combinatorial)
- CF 1166D — Cute Sequences (matrix-style)
- CF 1010F — Tree (combinatorial DP)

---

**Next:** [40-bit-manipulation](../40-bit-manipulation/)
