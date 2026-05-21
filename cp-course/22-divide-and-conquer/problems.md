# 22 — Divide and Conquer — Problems

---

## P1 — Modular exponentiation `a^b mod m`

(See README. Single most-used D&C primitive in CP.)

```rust
fn pow_mod(mut a: u64, mut b: u64, m: u64) -> u64 {
    let mut r = 1u64 % m;
    a %= m;
    while b > 0 {
        if b & 1 == 1 { r = r * a % m; }
        a = a * a % m;
        b >>= 1;
    }
    r
}
```

---

## P2 — Count inversions

(See [01-arrays](../01-arrays/problems.md) P16.)

---

## P3 — K-th smallest in unsorted array (quickselect)

(See [01-arrays](../01-arrays/problems.md) P20.)

---

## P4 — Pow(x, n) (LeetCode 50)

```java
static double myPow(double x, long n) {
    if (n < 0) { x = 1 / x; n = -n; }
    double r = 1;
    while (n > 0) {
        if ((n & 1) == 1) r *= x;
        x *= x;
        n >>= 1;
    }
    return r;
}
```

---

## P5 — Closest pair of points (sketch)

(See [43-geometry-basic](../43-geometry-basic/).)

---

## P6 — Skyline problem (D&C version)

**Problem.** Given a set of building intervals `(l, r, h)`, output the skyline silhouette as a list of "key points".

**D&C approach.** Recursively compute the skyline for left half and right half; merge them. Merging is O(n).

(Heavyweight; sweep-line + heap is the more common approach.)

---

## Practice

- LeetCode 50, 53, 215, 23 (merge K), 932 (beautiful array, recursive construction)
- CF 559C — Gerald and Giant Chess (combinatorics + D&C)
- CF 472C, 1268B (D&C variants)
- AtCoder ABC 152F (or similar)

---

**Next:** [23-greedy](../23-greedy/)
