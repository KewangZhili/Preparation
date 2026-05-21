# 19 — Sliding Window — Problems

---

## P1 — Sum / max / min in fixed window

(See README + [05](../05-queues-deques/).)

---

## P2 — Longest substring without repeating characters

```java
static int longestUnique(String s) {
    int[] last = new int[256];
    Arrays.fill(last, -1);
    int best = 0, l = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        if (last[c] >= l) l = last[c] + 1;
        last[c] = r;
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

---

## P3 — Subarrays with exactly K distinct

**Approach.** `atMostK(k) - atMostK(k - 1)`.

```java
static int subsExactK(int[] a, int k) {
    return atMostK(a, k) - atMostK(a, k - 1);
}
static int atMostK(int[] a, int k) {
    HashMap<Integer, Integer> cnt = new HashMap<>();
    int l = 0, ans = 0;
    for (int r = 0; r < a.length; r++) {
        cnt.merge(a[r], 1, Integer::sum);
        while (cnt.size() > k) {
            int v = cnt.merge(a[l], -1, Integer::sum);
            if (v == 0) cnt.remove(a[l]);
            l++;
        }
        ans += r - l + 1;
    }
    return ans;
}
```

---

## P4 — Minimum window substring

**Problem.** Given `s, t`. Find the smallest substring of `s` containing every character of `t` (with multiplicity).

**Approach.** Sliding window with frequency map of `t`. `need` = chars not yet satisfied. When `need == 0`, try to shrink left.

```java
static String minWindow(String s, String t) {
    int[] need = new int[256];
    for (char c : t.toCharArray()) need[c]++;
    int required = t.length();
    int bestLen = Integer.MAX_VALUE, bestL = 0;
    int l = 0;
    for (int r = 0; r < s.length(); r++) {
        if (--need[s.charAt(r)] >= 0) required--;
        while (required == 0) {
            if (r - l + 1 < bestLen) { bestLen = r - l + 1; bestL = l; }
            if (++need[s.charAt(l)] > 0) required++;
            l++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestL, bestL + bestLen);
}
```

---

## P5 — Longest subarray with sum ≤ K (positive values)

```java
static int longestSumLE(int[] a, int k) {
    int best = 0, sum = 0, l = 0;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];
        while (sum > k) sum -= a[l++];
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

---

## P6 — Number of subarrays with sum < K (positive values)

```java
static long countLE(int[] a, int k) {
    long ans = 0, sum = 0;
    int l = 0;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];
        while (sum > k) sum -= a[l++];
        ans += r - l + 1;
    }
    return ans;
}
```

---

## Practice

- LeetCode 3, 76, 209, 239, 159, 904, 1004, 1248, 992, 1438
- CF 1077C — Good Array (sliding-ish)
- CF 1234D — Distinct Characters Queries
- CF 1191D — Tokitsukaze and Strange Rectangle
- CF 1077D — Cutting Out (BS + sliding)

---

**Next:** [20-prefix-sums-difference](../20-prefix-sums-difference/)
