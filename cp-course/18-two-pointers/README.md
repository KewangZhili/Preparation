# 18 — Two Pointers

> Goal: turn nested-O(n²) loops into O(n) for sorted / monotone-structure problems. Crucial mid-level technique.

---

## 1. The pattern

**Two pointers** works when:
1. The array (or sequence) has some sortedness or monotone property.
2. As one pointer moves forward, the answer for the other pointer can only move in one direction.

This monotonicity lets you avoid restarting the inner loop — each pointer only advances forward, total work O(n).

---

## 2. Two flavors

### 2.1 Opposite-direction (sandwich)

Both ends advance toward each other:
```
l →                    ← r
```

Used for:
- Two-sum on a sorted array.
- Container with most water.
- Trapping rain water (alternative to stack).
- Palindrome verification.

```java
int l = 0, r = a.length - 1;
while (l < r) {
    if (condition) l++;
    else r--;
}
```

### 2.2 Same-direction (sliding window)

Both pointers move forward (`l ≤ r`); typically extending the window with `r` and shrinking from `l`:
```
[l ........ r]
```

Used for:
- Longest substring without repeating characters.
- Smallest subarray with sum ≥ K (positive values).
- Counting subarrays with at most K distinct values.

This overlaps heavily with the **sliding window** pattern in module [19](../19-sliding-window/).

---

## 3. Canonical two-sum on a sorted array

```java
static int[] twoSumSorted(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int s = a[l] + a[r];
        if (s == target) return new int[]{l, r};
        if (s < target) l++;
        else r--;
    }
    return new int[]{-1, -1};
}
```

```rust
fn two_sum_sorted(a: &[i64], target: i64) -> Option<(usize, usize)> {
    let (mut l, mut r) = (0usize, a.len() - 1);
    while l < r {
        let s = a[l] + a[r];
        if s == target { return Some((l, r)); }
        if s < target { l += 1; } else { r -= 1; }
    }
    None
}
```

The reason it's correct: increasing `l` (or decreasing `r`) only increases (decreases) the sum, so we never miss a valid pair.

---

## 4. Three-sum (sort + two pointers)

```java
static List<List<Integer>> threeSum(int[] a) {
    Arrays.sort(a);
    List<List<Integer>> out = new ArrayList<>();
    int n = a.length;
    for (int i = 0; i < n - 2; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;
        int l = i + 1, r = n - 1;
        while (l < r) {
            int s = a[i] + a[l] + a[r];
            if (s == 0) {
                out.add(List.of(a[i], a[l], a[r]));
                l++; r--;
                while (l < r && a[l] == a[l - 1]) l++;
                while (l < r && a[r] == a[r + 1]) r--;
            } else if (s < 0) l++;
            else r--;
        }
    }
    return out;
}
```

The deduplication step (`while a[l] == a[l-1]`) is a common gotcha — easy to forget and produce duplicate triples.

---

## 5. Container with most water

**Problem.** Heights `h[]`. Two vertical lines at indices `i, j`; water area = `min(h[i], h[j]) * (j - i)`. Maximize.

```java
static int maxArea(int[] h) {
    int l = 0, r = h.length - 1, best = 0;
    while (l < r) {
        int area = Math.min(h[l], h[r]) * (r - l);
        best = Math.max(best, area);
        if (h[l] < h[r]) l++;
        else r--;
    }
    return best;
}
```

**Why advancing the smaller side is correct:** the limiting factor is the smaller of `h[l], h[r]`. Moving the larger side inward can't improve the area (width shrinks; min height can't increase).

---

## 6. Same-direction: smallest subarray sum ≥ K (positive values)

```java
static int smallestSubarrayGTE(int[] a, int k) {
    int n = a.length, sum = 0, best = Integer.MAX_VALUE, l = 0;
    for (int r = 0; r < n; r++) {
        sum += a[r];
        while (sum >= k) {
            best = Math.min(best, r - l + 1);
            sum -= a[l++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

For non-negative arrays, this is the standard pattern. For arrays with negatives, you'd need prefix-sum + monotonic deque or different approach.

---

## 7. Aspects to know

- [x] Opposite-direction two pointers
- [x] Same-direction two pointers (sliding window)
- [x] Two-sum sorted, three-sum, four-sum
- [x] Container with most water
- [x] Smallest subarray sum ≥ K
- [x] Trapping rain water (two-pointer version)
- [x] Merge two sorted arrays
- [x] Find subarray with given sum (positives) / equal sum (prefix-sum + map)
- [x] Counting pairs with `a[i] + a[j] ≤ K` (sort + two pointers)

---

**Next:** [problems.md](./problems.md), then [19-sliding-window](../19-sliding-window/).
