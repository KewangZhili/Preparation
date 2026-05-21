# 39 — Combinatorics + Modular Arithmetic

> Goal: count things mod 10^9+7. nCr, Lucas, derangements, inclusion-exclusion — the toolbox for "count number of ways" problems.

---

## 1. The basic counts

| Quantity | Formula |
|---|---|
| Permutations of n | n! |
| Permutations of n choose k | n! / (n-k)! |
| Combinations C(n, k) | n! / (k! (n-k)!) |
| Multiset permutations | n! / (k1! k2! ... km!) |
| Stars and bars (n into k bins, each ≥ 0) | C(n + k - 1, k - 1) |
| Stars and bars (n into k bins, each ≥ 1) | C(n - 1, k - 1) |
| Catalan(n) | C(2n, n) / (n + 1) |

For competition, precompute factorials and their inverses (see [38](../38-number-theory/)). Then nCr is O(1) per query.

---

## 2. Lucas' theorem

For prime `p`, `C(n, k) mod p` can be computed by writing n and k in base p; multiply per-digit `C(n_i, k_i) mod p`.

Used when n is huge (e.g., 10^18) but p is small (10^6 or so).

```java
long lucas(long n, long k, long p) {
    if (k == 0) return 1;
    return C((int)(n % p), (int)(k % p)) * lucas(n / p, k / p, p) % p;
}
```

(Where `C(n, k)` for small n, k is precomputed factorials mod p.)

---

## 3. Inclusion–Exclusion

For "count things satisfying at least one of properties", use:
```
|A1 ∪ A2 ∪ ... ∪ Ak| = Σ|Ai| - Σ|Ai ∩ Aj| + Σ|Ai ∩ Aj ∩ Al| - ...
```

For "count satisfying *none*", use the complement: `|U| - |A1 ∪ A2 ∪ ...|`.

For each subset of properties, compute the count satisfying all of them; alternate sign by size.

When the universe is finite and properties are simple constraints, this is often the cleanest approach.

---

## 4. Derangements

`!n` = number of permutations of `[1..n]` with no fixed points.

Recurrence: `!n = (n - 1) * (!(n-1) + !(n-2))`.

Or via inclusion-exclusion: `!n = n! * sum_{k=0..n} (-1)^k / k!`.

---

## 5. Fibonacci by matrix exponentiation

For huge `n`, compute Fibonacci(n) mod p in O(log n):
```
[ F(n+1) ]   [ 1 1 ]^n   [ F(1) ]
[ F(n)   ] = [ 1 0 ]   * [ F(0) ]
```

Generalize: any linear recurrence can be written as matrix and power-by-squared.

---

## 6. Aspects to know

- [x] Factorial / inverse factorial precomp
- [x] nCr mod p
- [x] Multinomial coefficients
- [x] Stars and bars
- [x] Lucas' theorem (recognize)
- [x] Inclusion-exclusion
- [x] Derangements
- [x] Catalan numbers and combinatorial interpretations
- [x] Matrix exponentiation for linear recurrences
- [x] Generating functions (recognize)
- [x] Burnside / Pólya counting (advanced)

---

**Next:** [problems.md](./problems.md), then [40-bit-manipulation](../40-bit-manipulation/).
