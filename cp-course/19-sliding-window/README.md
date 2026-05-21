# 19 — Sliding Window

> Goal: solve "for each (or some) contiguous window, compute X" problems in O(n) total. Combine with hash maps and monotonic deques for the most-asked CP patterns.

---

## 1. The pattern

A sliding window is a same-direction two-pointer technique where you maintain some aggregate over the window `[l, r)` (or `[l, r]`):

```
[l       r]
   window
```

As `r` advances, the window grows. As `l` advances, it shrinks. Aggregates (sum, count, distinct, max) update in O(1) per move. Each index visits each pointer at most once → O(n).

---

## 2. Two flavors

### 2.1 Fixed-size window

Slide `r = l + k - 1`. Add `a[r]` when entering, subtract `a[l]` when leaving.

```java
// sum of every fixed-size-k window
long sum = 0;
for (int i = 0; i < k; i++) sum += a[i];
out[0] = sum;
for (int i = k; i < n; i++) {
    sum += a[i] - a[i - k];
    out[i - k + 1] = sum;
}
```

### 2.2 Variable-size window

Move `r` forward, expand window. Move `l` forward to shrink when an invariant is violated.

```java
int l = 0;
for (int r = 0; r < n; r++) {
    add(a[r]);                       // include a[r]
    while (!ok()) { remove(a[l++]); } // shrink until valid
    best = Math.max(best, r - l + 1);
}
```

This is the standard form for:
- Longest substring with at most K distinct chars.
- Longest subarray sum ≤ K.
- Smallest subarray with sum ≥ K.
- Number of subarrays with property X (with two-pass / "at-most-k" trick).

---

## 3. The "at-most-K minus at-most-(K-1)" trick

For "*exactly* K" problems, often easier to compute "at-most K" minus "at-most (K-1)".

For example, "number of subarrays with exactly K distinct elements":
- `f(k)` = "at most k distinct". Sliding window in O(n).
- Answer = `f(k) - f(k - 1)`.

This trick converts a "count exactly K" problem into two easy "count at most K" problems.

---

## 4. Sliding window minimum / maximum (monotonic deque)

When the aggregate is min or max over a *sliding* window, use a monotonic deque (covered in [05-queues-deques](../05-queues-deques/)).

```java
int[] slidingMax(int[] a, int k) {
    Deque<Integer> dq = new ArrayDeque<>();
    int n = a.length;
    int[] out = new int[n - k + 1];
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast();
        dq.addLast(i);
        if (dq.peekFirst() <= i - k) dq.pollFirst();
        if (i >= k - 1) out[i - k + 1] = a[dq.peekFirst()];
    }
    return out;
}
```

---

## 5. Longest substring with at most K distinct (variable-size)

```java
static int longestKDistinct(String s, int k) {
    HashMap<Character, Integer> cnt = new HashMap<>();
    int best = 0, l = 0;
    for (int r = 0; r < s.length(); r++) {
        cnt.merge(s.charAt(r), 1, Integer::sum);
        while (cnt.size() > k) {
            char c = s.charAt(l++);
            int v = cnt.merge(c, -1, Integer::sum);
            if (v == 0) cnt.remove(c);
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

---

## 6. Smallest subarray with sum ≥ K (positive numbers)

```java
static int smallestSum(int[] a, int k) {
    int best = Integer.MAX_VALUE, sum = 0, l = 0;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];
        while (sum >= k) {
            best = Math.min(best, r - l + 1);
            sum -= a[l++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

For arrays with negatives, sliding window doesn't work directly; you'd use prefix sum + sorted structure or similar.

---

## 7. Aspects to know

- [x] Fixed-size window (sum, max, min)
- [x] Variable-size window with invariant
- [x] At-most-K minus at-most-(K-1) for exact counts
- [x] Sliding window with hash map (distinct count, frequency)
- [x] Sliding window with monotonic deque (min/max)
- [x] Sliding window on strings (substring problems)
- [x] Anti-pattern: sliding window with negatives — usually doesn't work; use prefix sums + something else

---

**Next:** [problems.md](./problems.md), then [20-prefix-sums-difference](../20-prefix-sums-difference/).
