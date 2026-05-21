# 06 — Hash Maps & Sets — Problems

---

## P1 — Two sum (return indices)

**Java:**
```java
import java.util.*;
static int[] twoSum(int[] a, int k) {
    HashMap<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < a.length; i++) {
        Integer j = seen.get(k - a[i]);
        if (j != null) return new int[]{j, i};
        seen.putIfAbsent(a[i], i);
    }
    return new int[]{-1, -1};
}
```

**Rust:**
```rust
use std::collections::HashMap;
fn two_sum(a: &[i64], k: i64) -> Option<(usize, usize)> {
    let mut seen: HashMap<i64, usize> = HashMap::new();
    for (i, &x) in a.iter().enumerate() {
        if let Some(&j) = seen.get(&(k - x)) { return Some((j, i)); }
        seen.entry(x).or_insert(i);
    }
    None
}
```

---

## P2 — Longest consecutive sequence

**Problem.** Given an unsorted array, find the longest run of consecutive integers (in any order).

**Approach.** Put all values in a `HashSet`. For each `x` such that `x - 1` is *not* in the set (so `x` is a sequence start), walk `x+1, x+2, ...` while present.

**Java:**
```java
static int longestConsecutive(int[] a) {
    HashSet<Integer> s = new HashSet<>();
    for (int x : a) s.add(x);
    int best = 0;
    for (int x : s) {
        if (s.contains(x - 1)) continue;
        int len = 1;
        while (s.contains(x + len)) len++;
        best = Math.max(best, len);
    }
    return best;
}
```

**Rust:**
```rust
use std::collections::HashSet;
fn longest_consecutive(a: &[i64]) -> i32 {
    let s: HashSet<i64> = a.iter().copied().collect();
    let mut best = 0;
    for &x in &s {
        if s.contains(&(x - 1)) { continue; }
        let mut len = 1;
        while s.contains(&(x + len)) { len += 1; }
        best = best.max(len as i32);
    }
    best
}
```

O(n) average.

---

## P3 — Distinct elements in every window of size K

**Problem.** Sliding window of size k; output count of distinct values for every window.

**Java:**
```java
import java.util.*;
static int[] distinctInWindows(int[] a, int k) {
    int n = a.length;
    int[] out = new int[n - k + 1];
    HashMap<Integer, Integer> cnt = new HashMap<>();
    for (int i = 0; i < n; i++) {
        cnt.merge(a[i], 1, Integer::sum);
        if (i >= k) {
            int leaving = a[i - k];
            int v = cnt.merge(leaving, -1, Integer::sum);
            if (v == 0) cnt.remove(leaving);
        }
        if (i >= k - 1) out[i - k + 1] = cnt.size();
    }
    return out;
}
```

(Rust analog mechanical.)

---

## P4 — Top K frequent elements

**Problem.** Return the k most frequent values.

**Approach.** Frequency map, then heap of size k. (Or bucket-sort if range is small.)

**Java:**
```java
import java.util.*;

static List<Integer> topK(int[] a, int k) {
    HashMap<Integer, Integer> cnt = new HashMap<>();
    for (int x : a) cnt.merge(x, 1, Integer::sum);
    PriorityQueue<int[]> pq = new PriorityQueue<>((x, y) -> Integer.compare(x[1], y[1]));
    for (Map.Entry<Integer, Integer> e : cnt.entrySet()) {
        pq.add(new int[]{e.getKey(), e.getValue()});
        if (pq.size() > k) pq.poll();
    }
    List<Integer> out = new ArrayList<>();
    while (!pq.isEmpty()) out.add(0, pq.poll()[0]);
    return out;
}
```

**Rust:** use `BinaryHeap` with `Reverse` for min-heap. Same idea.

---

## P5 — Group anagrams

(Already in [02-strings](../02-strings/problems.md). Listed here as a hash-map exercise.)

---

## P6 — Subarray sum equals K (count)

(Already in [01-arrays](../01-arrays/problems.md). Quintessential hash-map problem.)

---

## P7 — Longest substring with K distinct characters

**Problem.** Longest contiguous substring with at most k distinct chars.

**Approach.** Sliding window + frequency map. When distinct > k, shrink left.

**Java:**
```java
static int longestKDistinct(String s, int k) {
    HashMap<Character, Integer> cnt = new HashMap<>();
    int best = 0, l = 0;
    for (int r = 0; r < s.length(); r++) {
        cnt.merge(s.charAt(r), 1, Integer::sum);
        while (cnt.size() > k) {
            char c = s.charAt(l);
            int v = cnt.merge(c, -1, Integer::sum);
            if (v == 0) cnt.remove(c);
            l++;
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

---

## P8 — Find missing positive (using set)

**Problem.** Smallest missing positive integer.

**Approach (simple).** Hash set; iterate `1, 2, 3, ...` until missing. O(n).

(There's a O(n) O(1)-extra in-place trick using sign-marking; the hash version is simpler.)

```java
static int firstMissing(int[] a) {
    HashSet<Integer> s = new HashSet<>();
    for (int x : a) s.add(x);
    int i = 1;
    while (s.contains(i)) i++;
    return i;
}
```

---

## Practice list

- LeetCode 1, 49, 128, 347, 560, 159, 41, 217 (contains duplicate), 219 (within k), 220 (within k diff)
- CF 4C — Registration system (HashMap of strings → counts)
- CF 1335C — Two Teams Composing (HashMap-ish + sort)
- CF 1186A — Vus the Cossack and a Contest (set difference)
- CF 1462B — Last Year's Substring (HashSet)

---

**Next:** [07-heaps-priority-queue](../07-heaps-priority-queue/)
