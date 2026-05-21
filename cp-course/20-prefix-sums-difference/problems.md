# 20 — Prefix Sums and Difference Arrays — Problems

---

## P1 — Range sum, 1D (with offline queries)

(Standard prefix sum. See README.)

---

## P2 — Number of subarrays with sum K

(See [01-arrays](../01-arrays/problems.md) P5 / README.)

---

## P3 — Range sum, 2D

```java
int R = m.length, C = m[0].length;
long[][] pref = new long[R + 1][C + 1];
for (int r = 0; r < R; r++)
    for (int c = 0; c < C; c++)
        pref[r+1][c+1] = pref[r][c+1] + pref[r+1][c] - pref[r][c] + m[r][c];

long sum = pref[r2+1][c2+1] - pref[r1][c2+1] - pref[r2+1][c1] + pref[r1][c1];
```

Same in Rust with `Vec<Vec<i64>>`.

---

## P4 — Range update + final array (1D diff)

(See [01-arrays](../01-arrays/problems.md) P15.)

---

## P5 — Range update + final matrix (2D diff)

```java
long[][] diff = new long[R + 1][C + 1];
for (int[] u : updates) {
    int r1 = u[0], c1 = u[1], r2 = u[2], c2 = u[3]; long v = u[4];
    diff[r1][c1]     += v;
    diff[r1][c2 + 1] -= v;
    diff[r2 + 1][c1]     -= v;
    diff[r2 + 1][c2 + 1] += v;
}
// take 2D prefix sum
for (int r = 0; r <= R; r++)
    for (int c = 1; c <= C; c++)
        diff[r][c] += diff[r][c - 1];
for (int c = 0; c <= C; c++)
    for (int r = 1; r <= R; r++)
        diff[r][c] += diff[r - 1][c];
// answer in diff[r][c] for 0 <= r < R, 0 <= c < C
```

CF 524F-style problems use this.

---

## P6 — Subarray sum divisible by K (count)

(See README.)

LeetCode 974. CF 1006C — Three Parts of an Array.

---

## P7 — Maximum sum of K consecutive elements

```java
long sum = 0;
for (int i = 0; i < k; i++) sum += a[i];
long best = sum;
for (int i = k; i < n; i++) {
    sum += a[i] - a[i - k];
    best = Math.max(best, sum);
}
```

A trivial fixed-window-sum problem. Use prefix sum or sliding window — same thing.

---

## P8 — Equilibrium index

**Problem.** Find any index `i` such that sum of `a[0..i)` equals sum of `a[i+1..n)`.

```java
long total = 0;
for (long x : a) total += x;
long left = 0;
for (int i = 0; i < n; i++) {
    if (left == total - left - a[i]) return i;
    left += a[i];
}
return -1;
```

Equivalently with prefix sums: `pref[i] == pref[n] - pref[i+1]`.

---

## Practice

- LeetCode 303, 304, 1248, 974, 525 (subarray equal 0/1), 560
- CF 1490D, 1364B, 1167B, 466C
- CF 1175D — Array Splitting (prefix-sum greedy)
- CF 466C — Number of Ways

---

**Next:** [21-recursion-backtracking](../21-recursion-backtracking/)
