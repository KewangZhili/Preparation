# 07 — Heaps — Problems

---

## P1 — K-th largest element

**Problem.** Return the k-th largest in `a[]`.

**Approach (heap).** Min-heap of size k. After processing all, top is k-th largest. O(n log k).

**Java:**
```java
import java.util.*;
static int kthLargest(int[] a, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int x : a) {
        pq.add(x);
        if (pq.size() > k) pq.poll();
    }
    return pq.peek();
}
```

**Rust:**
```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn kth_largest(a: &[i64], k: usize) -> i64 {
    let mut h: BinaryHeap<Reverse<i64>> = BinaryHeap::new();
    for &x in a {
        h.push(Reverse(x));
        if h.len() > k { h.pop(); }
    }
    h.peek().unwrap().0
}
```

(Quickselect (in [01-arrays](../01-arrays/problems.md)) is O(n) average, but heap is fine for most contest constraints.)

---

## P2 — Merge K sorted lists/arrays

**Problem.** Given k sorted arrays of total length n, merge into one sorted array.

**Approach.** Min-heap of (value, array-id, idx). Pop min, push next.

**Java:**
```java
import java.util.*;
static int[] mergeK(int[][] arrs) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    int total = 0;
    for (int i = 0; i < arrs.length; i++) {
        if (arrs[i].length > 0) pq.add(new int[]{arrs[i][0], i, 0});
        total += arrs[i].length;
    }
    int[] out = new int[total];
    int idx = 0;
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        out[idx++] = cur[0];
        int ai = cur[1], pos = cur[2];
        if (pos + 1 < arrs[ai].length) pq.add(new int[]{arrs[ai][pos + 1], ai, pos + 1});
    }
    return out;
}
```

(Rust analog: heap of `(Reverse<i64>, usize, usize)`.)

---

## P3 — Find K closest points to origin

**Problem.** N points in 2D. Return the k closest to the origin by Euclidean distance.

**Approach.** Max-heap of size k by squared distance. (Use squared to avoid floats.)

**Java:**
```java
static int[][] kClosest(int[][] pts, int k) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) ->
        Long.compare((long)b[0]*b[0]+(long)b[1]*b[1], (long)a[0]*a[0]+(long)a[1]*a[1]));
    for (int[] p : pts) {
        pq.add(p);
        if (pq.size() > k) pq.poll();
    }
    return pq.toArray(new int[0][]);
}
```

---

## P4 — Top K frequent elements

(Already in [06](../06-hash-maps-sets/problems.md). Heap-based version.)

---

## P5 — Median of stream

(See README. Two-heap pattern.)

**Rust:**
```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

struct Median {
    lo: BinaryHeap<i64>,                 // max-heap
    hi: BinaryHeap<Reverse<i64>>,        // min-heap
}

impl Median {
    fn new() -> Self { Self { lo: BinaryHeap::new(), hi: BinaryHeap::new() } }
    fn add(&mut self, x: i64) {
        self.lo.push(x);
        let top = self.lo.pop().unwrap();
        self.hi.push(Reverse(top));
        if self.hi.len() > self.lo.len() {
            let r = self.hi.pop().unwrap().0;
            self.lo.push(r);
        }
    }
    fn median(&self) -> f64 {
        if self.lo.len() > self.hi.len() {
            *self.lo.peek().unwrap() as f64
        } else {
            (*self.lo.peek().unwrap() as f64 + self.hi.peek().unwrap().0 as f64) / 2.0
        }
    }
}
```

---

## P6 — Reorganize string (no two adjacent equal)

**Problem.** Given a string, rearrange so no two adjacent characters are the same. Return any valid rearrangement, or "" if impossible.

**Approach.** Frequency count; max-heap by count. Pop two highest-count chars, append, decrement, push back if > 0.

**Java:**
```java
static String reorganize(String s) {
    int[] cnt = new int[26];
    for (char c : s.toCharArray()) cnt[c - 'a']++;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(b[1], a[1]));
    for (int i = 0; i < 26; i++) if (cnt[i] > 0) pq.add(new int[]{i, cnt[i]});
    StringBuilder sb = new StringBuilder();
    while (pq.size() >= 2) {
        int[] a = pq.poll(), b = pq.poll();
        sb.append((char)(a[0] + 'a'));
        sb.append((char)(b[0] + 'a'));
        if (--a[1] > 0) pq.add(a);
        if (--b[1] > 0) pq.add(b);
    }
    if (!pq.isEmpty()) {
        int[] last = pq.poll();
        if (last[1] > 1) return "";
        sb.append((char)(last[0] + 'a'));
    }
    return sb.toString();
}
```

---

## P7 — IPO (greedy + heap)

**Problem.** N projects, each with capital required and profit. Starting capital `w`. Pick at most `k` projects (each at most once). After each, capital increases by profit. Maximize final capital.

**Approach.** Sort projects by capital required. Min-heap by required-capital pulls in newly affordable projects; max-heap by profit picks the most profitable affordable one each round.

```java
static int findMaxCapital(int k, int w, int[] profits, int[] capital) {
    int n = profits.length;
    Integer[] idx = new Integer[n];
    for (int i = 0; i < n; i++) idx[i] = i;
    Arrays.sort(idx, (x, y) -> Integer.compare(capital[x], capital[y]));
    PriorityQueue<Integer> pq = new PriorityQueue<>(Comparator.reverseOrder());
    int j = 0;
    for (int t = 0; t < k; t++) {
        while (j < n && capital[idx[j]] <= w) pq.add(profits[idx[j++]]);
        if (pq.isEmpty()) break;
        w += pq.poll();
    }
    return w;
}
```

---

## Practice

- LeetCode 215, 23, 973, 347, 295, 480 (sliding window median), 502 (IPO), 1167, 767
- CF 1374D — Zero Remainder Array (sort + heap)
- CF 1411C — Cyclic Permutations (heap-greedy patterns)
- CF Dijkstra problems: 20C, 295B, 1064E

---

**Next:** [08-trees-binary](../08-trees-binary/)
