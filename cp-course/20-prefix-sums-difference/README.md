# 20 — Prefix Sums and Difference Arrays

> Goal: O(1) range sum after O(n) prep. O(1) range update by post-processing. The simplest "data structure" you'll write — and one of the most-used.

---

## 1. 1D prefix sum

For `a[0..n)`, define `pref[0] = 0` and `pref[i] = a[0] + a[1] + ... + a[i-1]`.

Range sum `a[l..r)` (exclusive r) = `pref[r] - pref[l]`.
Range sum `a[l..=r]` = `pref[r+1] - pref[l]`.

```java
long[] pref = new long[n + 1];
for (int i = 0; i < n; i++) pref[i + 1] = pref[i] + a[i];

long sum = pref[r + 1] - pref[l];   // inclusive [l, r]
```

```rust
let mut pref = vec![0i64; n + 1];
for i in 0..n { pref[i + 1] = pref[i] + a[i]; }
let sum = pref[r + 1] - pref[l];
```

O(n) prep, O(1) per query.

---

## 2. 2D prefix sum

For matrix `a[R][C]`, define `pref[r+1][c+1] = pref[r][c+1] + pref[r+1][c] - pref[r][c] + a[r][c]`.

Sum of submatrix from `(r1, c1)` to `(r2, c2)` (inclusive):
```
pref[r2+1][c2+1] - pref[r1][c2+1] - pref[r2+1][c1] + pref[r1][c1]
```

```java
long[][] pref = new long[R + 1][C + 1];
for (int r = 0; r < R; r++)
    for (int c = 0; c < C; c++)
        pref[r+1][c+1] = pref[r][c+1] + pref[r+1][c] - pref[r][c] + a[r][c];

long sum = pref[r2+1][c2+1] - pref[r1][c2+1] - pref[r2+1][c1] + pref[r1][c1];
```

The inclusion-exclusion is the key formula. Memorize it.

---

## 3. 1D difference array — range update, query at end

For *offline* range updates ("add `v` to `a[l..=r]`"), use the difference trick.

```java
long[] diff = new long[n + 1];
for (each update (l, r, v)):
    diff[l] += v;
    diff[r + 1] -= v;

// final array = prefix sum of diff
long[] a = new long[n];
a[0] = diff[0];
for (int i = 1; i < n; i++) a[i] = a[i - 1] + diff[i];
```

O(1) per update, O(n) post-processing. Total O(Q + n) for Q updates.

---

## 4. 2D difference array — rectangle update, query at end

For "add `v` to submatrix from `(r1, c1)` to `(r2, c2)`":

```java
long[][] diff = new long[R + 1][C + 1];
diff[r1][c1] += v;
diff[r1][c2 + 1] -= v;
diff[r2 + 1][c1] -= v;
diff[r2 + 1][c2 + 1] += v;

// later, take 2D prefix sum to get final values
```

After all updates, compute 2D prefix sum of `diff`. Each cell's final value is the prefix sum.

---

## 5. Prefix sum tricks

### 5.1 Subarray sum equals K (count)

```java
HashMap<Long, Integer> cnt = new HashMap<>();
cnt.put(0L, 1);
long pref = 0, ans = 0;
for (int x : a) {
    pref += x;
    ans += cnt.getOrDefault(pref - k, 0);
    cnt.merge(pref, 1, Integer::sum);
}
```

(Already in [01-arrays](../01-arrays/problems.md). Comes back constantly.)

### 5.2 Subarray with sum divisible by K

Use `pref[i] mod k` as the key.

```java
HashMap<Long, Integer> cnt = new HashMap<>();
cnt.put(0L, 1);
long pref = 0, ans = 0;
for (int x : a) {
    pref = ((pref + x) % k + k) % k;       // safe modulo
    ans += cnt.getOrDefault(pref, 0);
    cnt.merge(pref, 1, Integer::sum);
}
```

### 5.3 Maximum subarray sum (Kadane via prefix)

`max(pref[r] - min(pref[0..r]))`. (Equivalent to Kadane.)

### 5.4 XOR prefix

Same idea but XOR is commutative-and-self-inverse, so `xor[l..r] = xor_pref[r+1] ^ xor_pref[l]`.

For "subarray with XOR equal to K", same hash-map trick works.

---

## 6. Aspects to know

- [x] 1D prefix sum
- [x] 2D prefix sum
- [x] 1D difference array
- [x] 2D difference array
- [x] Subarray sum equals K, divisible by K, with XOR K
- [x] Prefix max / min (with monotone consideration)
- [x] Prefix product (careful with mod and zeros)

---

**Next:** [problems.md](./problems.md), then [21-recursion-backtracking](../21-recursion-backtracking/).
