# 18 — Two Pointers — Problems

---

## P1 — Two-sum sorted, three-sum, container with most water

(See README.)

---

## P2 — Count pairs with sum ≤ K (sorted)

```java
Arrays.sort(a);
int l = 0, r = a.length - 1;
long cnt = 0;
while (l < r) {
    if (a[l] + a[r] <= k) { cnt += r - l; l++; }
    else r--;
}
```

```rust
let mut a = a.clone(); a.sort_unstable();
let (mut l, mut r) = (0usize, a.len() - 1);
let mut cnt = 0i64;
while l < r {
    if a[l] + a[r] <= k { cnt += (r - l) as i64; l += 1; }
    else { r -= 1; }
}
```

---

## P3 — Subarray with given sum (positive array)

```java
static int[] subarraySum(int[] a, int target) {
    int l = 0, sum = 0;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];
        while (sum > target) sum -= a[l++];
        if (sum == target) return new int[]{l, r};
    }
    return new int[]{-1, -1};
}
```

---

## P4 — Merge two sorted arrays into one sorted array

```java
static int[] merge(int[] a, int[] b) {
    int n = a.length, m = b.length;
    int[] out = new int[n + m];
    int i = 0, j = 0, k = 0;
    while (i < n && j < m) out[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
    while (i < n) out[k++] = a[i++];
    while (j < m) out[k++] = b[j++];
    return out;
}
```

The merge step underlies merge sort.

---

## P5 — Squares of a sorted array (with negatives)

**Problem.** Array sorted in ascending. Some are negative. Output an array of their squares, sorted.

**Approach.** Two pointers from both ends. Whichever has a larger square goes to the back of the output.

```java
static int[] sortedSquares(int[] a) {
    int n = a.length;
    int[] out = new int[n];
    int l = 0, r = n - 1, k = n - 1;
    while (l <= r) {
        if (Math.abs(a[l]) > Math.abs(a[r])) out[k--] = a[l] * a[l++];
        else                                  out[k--] = a[r] * a[r--];
    }
    return out;
}
```

---

## Practice

- LeetCode 167, 15, 16, 11, 42, 88, 977, 19, 75
- CF 6E (sliding-window-ish), 165C (two-pointer + prefix sums), 279B
- CF 1183D (sort + scan)
- CF 1066B (greedy + two pointers)

---

**Next:** [19-sliding-window](../19-sliding-window/)
