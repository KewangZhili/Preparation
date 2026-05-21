# 01 — Arrays — Standard Problems

> Solve each in both Java and Rust. Aim to write the code without looking at the solution after one or two readings.

---

## P1 — Sum of an array

**Problem.** Given `n` integers, output their sum.

**Approach.** Single pass, accumulator. O(n).

**Java:**
```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws IOException {
        StreamTokenizer in = new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));
        in.nextToken(); int n = (int) in.nval;
        long sum = 0;
        for (int i = 0; i < n; i++) { in.nextToken(); sum += (long) in.nval; }
        System.out.println(sum);
    }
}
```

**Rust:**
```rust
use std::io::{self, Read};

fn main() {
    let mut s = String::new();
    io::stdin().read_to_string(&mut s).unwrap();
    let mut it = s.split_ascii_whitespace();
    let n: usize = it.next().unwrap().parse().unwrap();
    let sum: i64 = (0..n).map(|_| it.next().unwrap().parse::<i64>().unwrap()).sum();
    println!("{}", sum);
}
```

---

## P2 — Maximum subarray sum (Kadane's algorithm)

**Problem.** Given `n` integers (possibly negative), find the maximum sum of any non-empty contiguous subarray.

**Approach.** Maintain `cur` (best ending at current index) and `best` (overall best):
- `cur = max(a[i], cur + a[i])`
- `best = max(best, cur)`

O(n).

**Java:**
```java
static long kadane(long[] a) {
    long best = a[0], cur = a[0];
    for (int i = 1; i < a.length; i++) {
        cur = Math.max(a[i], cur + a[i]);
        best = Math.max(best, cur);
    }
    return best;
}
```

**Rust:**
```rust
fn kadane(a: &[i64]) -> i64 {
    let mut best = a[0];
    let mut cur = a[0];
    for &x in &a[1..] {
        cur = cur.max(0) + x;             // alternative form
        best = best.max(cur);
    }
    best
}
```

Edge case: all-negative arrays → return the largest single element. Both forms above handle that correctly.

---

## P3 — Two-sum: pair with given sum

**Problem.** Given `n` integers and target `k`, are there indices `i < j` with `a[i] + a[j] == k`?

**Approach.** Walk left-to-right. For each `x`, check if `k - x` was seen before. Hash set. O(n).

**Java:**
```java
import java.util.*;

static boolean twoSum(int[] a, int k) {
    HashSet<Integer> seen = new HashSet<>();
    for (int x : a) {
        if (seen.contains(k - x)) return true;
        seen.add(x);
    }
    return false;
}
```

**Rust:**
```rust
use std::collections::HashSet;

fn two_sum(a: &[i64], k: i64) -> bool {
    let mut seen: HashSet<i64> = HashSet::new();
    for &x in a {
        if seen.contains(&(k - x)) { return true; }
        seen.insert(x);
    }
    false
}
```

---

## P4 — Pair count with sum K

**Problem.** Count pairs `(i, j)`, `i < j`, with `a[i] + a[j] == k`.

**Approach.** Same as P3, but accumulate counts. Track `seen[x]` = how many times `x` appeared so far. Before inserting, add `seen[k - x]` to the answer.

**Java:**
```java
import java.util.*;

static long countPairs(long[] a, long k) {
    HashMap<Long, Long> seen = new HashMap<>();
    long ans = 0;
    for (long x : a) {
        ans += seen.getOrDefault(k - x, 0L);
        seen.merge(x, 1L, Long::sum);
    }
    return ans;
}
```

**Rust:**
```rust
use std::collections::HashMap;

fn count_pairs(a: &[i64], k: i64) -> i64 {
    let mut seen: HashMap<i64, i64> = HashMap::new();
    let mut ans = 0i64;
    for &x in a {
        ans += *seen.get(&(k - x)).unwrap_or(&0);
        *seen.entry(x).or_insert(0) += 1;
    }
    ans
}
```

---

## P5 — Subarray sum equals K (count subarrays)

**Problem.** Count contiguous subarrays whose sum is exactly `k`.

**Approach.** Prefix sums + hash map. Let `pref[r]` be the sum of `a[0..r]`. Subarray `a[l..r]` has sum `pref[r] - pref[l] = k`, so `pref[l] = pref[r] - k`. Walk `r` left-to-right; for each `r`, count how many `l < r` have `pref[l] == pref[r] - k`.

O(n).

**Java:**
```java
import java.util.*;

static long subarraysSumK(long[] a, long k) {
    HashMap<Long, Long> count = new HashMap<>();
    count.put(0L, 1L);
    long pref = 0, ans = 0;
    for (long x : a) {
        pref += x;
        ans += count.getOrDefault(pref - k, 0L);
        count.merge(pref, 1L, Long::sum);
    }
    return ans;
}
```

**Rust:**
```rust
use std::collections::HashMap;

fn subarrays_sum_k(a: &[i64], k: i64) -> i64 {
    let mut count: HashMap<i64, i64> = HashMap::new();
    count.insert(0, 1);
    let (mut pref, mut ans) = (0i64, 0i64);
    for &x in a {
        pref += x;
        ans += *count.get(&(pref - k)).unwrap_or(&0);
        *count.entry(pref).or_insert(0) += 1;
    }
    ans
}
```

---

## P6 — Move zeros to the end (preserve order of non-zeros)

**Problem.** Given `int[] a`, rearrange so all zeros are at the end and non-zeros preserve relative order.

**Approach.** Two indices: `write` and `read`. Walk `read`; when `a[read] != 0`, `a[write++] = a[read]`. After the loop, fill `a[write..]` with zeros. O(n), O(1) extra.

**Java:**
```java
static void moveZeros(int[] a) {
    int w = 0;
    for (int r = 0; r < a.length; r++) {
        if (a[r] != 0) a[w++] = a[r];
    }
    while (w < a.length) a[w++] = 0;
}
```

**Rust:**
```rust
fn move_zeros(a: &mut [i64]) {
    let mut w = 0;
    for r in 0..a.len() {
        if a[r] != 0 { a[w] = a[r]; w += 1; }
    }
    for x in &mut a[w..] { *x = 0; }
}
```

---

## P7 — Dutch national flag (sort 0/1/2)

**Problem.** Array of 0, 1, 2. Sort in O(n) and O(1) extra.

**Approach.** Three pointers `lo, mid, hi`:
- 0..lo: 0s.
- lo..mid: 1s.
- hi+1..n: 2s.
- Walk `mid`: 0 → swap with `lo`, advance both; 1 → just advance `mid`; 2 → swap with `hi`, decrement `hi`.

**Java:**
```java
static void sort012(int[] a) {
    int lo = 0, mid = 0, hi = a.length - 1;
    while (mid <= hi) {
        if (a[mid] == 0)      { int t = a[lo]; a[lo] = a[mid]; a[mid] = t; lo++; mid++; }
        else if (a[mid] == 1) { mid++; }
        else                  { int t = a[mid]; a[mid] = a[hi]; a[hi] = t; hi--; }
    }
}
```

**Rust:**
```rust
fn sort_012(a: &mut [i32]) {
    let mut lo = 0usize;
    let mut mid = 0usize;
    let mut hi = a.len() as i64 - 1;
    while mid as i64 <= hi {
        match a[mid] {
            0 => { a.swap(lo, mid); lo += 1; mid += 1; }
            1 => { mid += 1; }
            _ => { a.swap(mid, hi as usize); hi -= 1; }
        }
    }
}
```

---

## P8 — Rotate array right by k

**Problem.** Rotate right by `k` in O(1) extra.

**Approach.** Three reversals. `k %= n`. Reverse `a[0..n]`, reverse `a[0..k]`, reverse `a[k..n]`.

**Java:**
```java
static void rotateRight(int[] a, int k) {
    int n = a.length;
    k = ((k % n) + n) % n;
    reverse(a, 0, n - 1);
    reverse(a, 0, k - 1);
    reverse(a, k, n - 1);
}
static void reverse(int[] a, int i, int j) {
    while (i < j) { int t = a[i]; a[i] = a[j]; a[j] = t; i++; j--; }
}
```

**Rust:**
```rust
fn rotate_right(a: &mut [i64], k: usize) {
    let n = a.len();
    let k = k % n;
    a.reverse();
    a[..k].reverse();
    a[k..].reverse();
}
```

---

## P9 — Find missing number from 1..n+1

**Problem.** `n` distinct integers from `1..=n+1`. Find the missing one.

**Approach.** XOR trick: `xor(a) ^ xor(1..=n+1)` is the missing one.

**Java:**
```java
static int missing(int[] a) {
    int xor = a.length + 1;
    for (int i = 0; i < a.length; i++) xor ^= a[i] ^ (i + 1);
    return xor;
}
```

**Rust:**
```rust
fn missing(a: &[i64]) -> i64 {
    let mut xor = a.len() as i64 + 1;
    for (i, &x) in a.iter().enumerate() {
        xor ^= x ^ (i as i64 + 1);
    }
    xor
}
```

---

## P10 — Majority element (Boyer–Moore)

**Problem.** Find the element that appears more than `n/2` times. Guaranteed to exist.

**Approach.** Boyer–Moore voting: maintain candidate + count. If count is 0, set candidate. If `x == candidate`, count++; else count--. After the pass, candidate is the majority.

**Java:**
```java
static int majority(int[] a) {
    int candidate = 0, count = 0;
    for (int x : a) {
        if (count == 0) candidate = x;
        count += (x == candidate) ? 1 : -1;
    }
    return candidate;
}
```

**Rust:**
```rust
fn majority(a: &[i64]) -> i64 {
    let mut candidate = 0i64;
    let mut count = 0i64;
    for &x in a {
        if count == 0 { candidate = x; }
        count += if x == candidate { 1 } else { -1 };
    }
    candidate
}
```

---

## P11 — Best time to buy and sell stock

**Problem.** Array `p[0..n)` of prices. One buy + one sell. Maximize profit.

**Approach.** Track minimum so far. For each `i`, profit = `p[i] - min_so_far`.

**Java:**
```java
static int maxProfit(int[] p) {
    int best = 0, minSoFar = Integer.MAX_VALUE;
    for (int x : p) {
        minSoFar = Math.min(minSoFar, x);
        best = Math.max(best, x - minSoFar);
    }
    return best;
}
```

**Rust:**
```rust
fn max_profit(p: &[i64]) -> i64 {
    let mut best = 0i64;
    let mut min_so_far = i64::MAX;
    for &x in p {
        min_so_far = min_so_far.min(x);
        best = best.max(x - min_so_far);
    }
    best
}
```

---

## P12 — Maximum product subarray

**Problem.** Maximum product of any contiguous non-empty subarray. Negative values flip sign.

**Approach.** Track both `maxEnding` and `minEnding`. New max = `max(x, x*maxEnding, x*minEnding)`. Same for min.

**Java:**
```java
static long maxProduct(long[] a) {
    long best = a[0], hi = a[0], lo = a[0];
    for (int i = 1; i < a.length; i++) {
        long x = a[i];
        long nhi = Math.max(x, Math.max(x * hi, x * lo));
        long nlo = Math.min(x, Math.min(x * hi, x * lo));
        hi = nhi; lo = nlo;
        best = Math.max(best, hi);
    }
    return best;
}
```

**Rust:**
```rust
fn max_product(a: &[i64]) -> i64 {
    let (mut best, mut hi, mut lo) = (a[0], a[0], a[0]);
    for &x in &a[1..] {
        let nhi = x.max(x * hi).max(x * lo);
        let nlo = x.min(x * hi).min(x * lo);
        hi = nhi; lo = nlo;
        best = best.max(hi);
    }
    best
}
```

---

## P13 — Maximum sum of non-adjacent elements (1D house-robber DP)

**Problem.** Choose a subset of `a[]` such that no two adjacent are picked. Maximize sum.

**Approach.** DP. `dp[i] = max(dp[i-1], dp[i-2] + a[i])`. O(n) time, O(1) space.

**Java:**
```java
static long rob(long[] a) {
    long prev2 = 0, prev1 = 0;
    for (long x : a) {
        long cur = Math.max(prev1, prev2 + x);
        prev2 = prev1; prev1 = cur;
    }
    return prev1;
}
```

**Rust:**
```rust
fn rob(a: &[i64]) -> i64 {
    let (mut p2, mut p1) = (0i64, 0i64);
    for &x in a {
        let cur = p1.max(p2 + x);
        p2 = p1; p1 = cur;
    }
    p1
}
```

---

## P14 — Range sum queries (offline, with prefix sums)

**Problem.** Given `a[]` and many queries `(l, r)` (0-indexed, inclusive), output sum of `a[l..=r]`.

**Approach.** Build `pref[i] = a[0] + ... + a[i-1]`. Answer = `pref[r+1] - pref[l]`.

**Java:**
```java
static long[] buildPref(long[] a) {
    long[] p = new long[a.length + 1];
    for (int i = 0; i < a.length; i++) p[i + 1] = p[i] + a[i];
    return p;
}
static long rangeSum(long[] pref, int l, int r) {
    return pref[r + 1] - pref[l];
}
```

**Rust:**
```rust
fn build_pref(a: &[i64]) -> Vec<i64> {
    let mut p = vec![0i64; a.len() + 1];
    for i in 0..a.len() { p[i + 1] = p[i] + a[i]; }
    p
}
fn range_sum(pref: &[i64], l: usize, r: usize) -> i64 {
    pref[r + 1] - pref[l]
}
```

---

## P15 — Range update + final array (difference array)

**Problem.** Start with `a[0..n)` zeros. Apply `q` updates each "add `v` to all `a[l..=r]`". Output final array.

**Approach.** Difference array. `diff[l] += v; diff[r+1] -= v;`. Final = prefix sum of diff.

**Java:**
```java
static long[] applyUpdates(int n, int[][] updates) {
    long[] diff = new long[n + 1];
    for (int[] u : updates) {
        int l = u[0], r = u[1]; long v = u[2];
        diff[l] += v;
        diff[r + 1] -= v;
    }
    long[] a = new long[n];
    a[0] = diff[0];
    for (int i = 1; i < n; i++) a[i] = a[i - 1] + diff[i];
    return a;
}
```

**Rust:**
```rust
fn apply_updates(n: usize, updates: &[(usize, usize, i64)]) -> Vec<i64> {
    let mut diff = vec![0i64; n + 1];
    for &(l, r, v) in updates {
        diff[l] += v;
        diff[r + 1] -= v;
    }
    let mut a = vec![0i64; n];
    a[0] = diff[0];
    for i in 1..n { a[i] = a[i - 1] + diff[i]; }
    a
}
```

---

## P16 — Count inversions (merge sort)

**Problem.** Number of pairs `(i, j)` with `i < j` and `a[i] > a[j]`.

**Approach.** Modified merge sort. While merging, when picking an element from the right half before exhausting the left, the remaining left elements are all "inversions" with that element.

**Java:**
```java
static long inversions(long[] a) {
    long[] tmp = new long[a.length];
    return mergeSort(a, tmp, 0, a.length - 1);
}
static long mergeSort(long[] a, long[] t, int l, int r) {
    if (l >= r) return 0;
    int m = (l + r) >>> 1;
    long c = mergeSort(a, t, l, m) + mergeSort(a, t, m + 1, r);
    int i = l, j = m + 1, k = l;
    while (i <= m && j <= r) {
        if (a[i] <= a[j]) t[k++] = a[i++];
        else { t[k++] = a[j++]; c += m - i + 1; }
    }
    while (i <= m) t[k++] = a[i++];
    while (j <= r) t[k++] = a[j++];
    for (int x = l; x <= r; x++) a[x] = t[x];
    return c;
}
```

**Rust:**
```rust
fn inversions(a: &mut [i64]) -> i64 {
    let mut tmp = a.to_vec();
    merge_sort(a, &mut tmp, 0, a.len())
}
fn merge_sort(a: &mut [i64], t: &mut [i64], l: usize, r: usize) -> i64 {
    if r - l <= 1 { return 0; }
    let m = (l + r) / 2;
    let mut c = merge_sort(a, t, l, m) + merge_sort(a, t, m, r);
    let (mut i, mut j, mut k) = (l, m, l);
    while i < m && j < r {
        if a[i] <= a[j] { t[k] = a[i]; i += 1; }
        else { t[k] = a[j]; j += 1; c += (m - i) as i64; }
        k += 1;
    }
    while i < m { t[k] = a[i]; i += 1; k += 1; }
    while j < r { t[k] = a[j]; j += 1; k += 1; }
    a[l..r].copy_from_slice(&t[l..r]);
    c
}
```

---

## P17 — Find duplicates (one-pass with values as indices)

**Problem.** `a[]` of `n` integers in `[1, n]`. Some appear twice. Find duplicates in O(n) time, O(1) extra (modify input allowed).

**Approach.** For each `x = |a[i]|`, mark `a[x-1] = -a[x-1]`. If already negative, `x` is a duplicate.

**Java:**
```java
import java.util.*;

static List<Integer> findDuplicates(int[] a) {
    List<Integer> out = new ArrayList<>();
    for (int i = 0; i < a.length; i++) {
        int x = Math.abs(a[i]);
        if (a[x - 1] < 0) out.add(x);
        else a[x - 1] = -a[x - 1];
    }
    return out;
}
```

**Rust:**
```rust
fn find_duplicates(a: &mut [i64]) -> Vec<i64> {
    let mut out = Vec::new();
    for i in 0..a.len() {
        let x = a[i].abs();
        let idx = (x - 1) as usize;
        if a[idx] < 0 { out.push(x); }
        else { a[idx] = -a[idx]; }
    }
    out
}
```

---

## P18 — Trapping rain water

**Problem.** Heights array. Compute total water trapped after rain.

**Approach.** Two pointers. Maintain `leftMax`, `rightMax`. At each step, the lesser side determines what's trapped at that index.

**Java:**
```java
static long trap(int[] h) {
    int l = 0, r = h.length - 1;
    int lm = 0, rm = 0;
    long ans = 0;
    while (l < r) {
        if (h[l] < h[r]) {
            lm = Math.max(lm, h[l]);
            ans += lm - h[l];
            l++;
        } else {
            rm = Math.max(rm, h[r]);
            ans += rm - h[r];
            r--;
        }
    }
    return ans;
}
```

**Rust:**
```rust
fn trap(h: &[i64]) -> i64 {
    let (mut l, mut r) = (0usize, h.len() - 1);
    let (mut lm, mut rm) = (0i64, 0i64);
    let mut ans = 0i64;
    while l < r {
        if h[l] < h[r] {
            lm = lm.max(h[l]);
            ans += lm - h[l];
            l += 1;
        } else {
            rm = rm.max(h[r]);
            ans += rm - h[r];
            r -= 1;
        }
    }
    ans
}
```

---

## P19 — Merge intervals

**Problem.** Given intervals `[l, r]`, merge overlapping ones.

**Approach.** Sort by start. Iterate; if next overlaps current, extend; else start a new interval.

**Java:**
```java
import java.util.*;

static int[][] mergeIntervals(int[][] in) {
    Arrays.sort(in, (x, y) -> Integer.compare(x[0], y[0]));
    ArrayList<int[]> out = new ArrayList<>();
    for (int[] cur : in) {
        if (!out.isEmpty() && cur[0] <= out.get(out.size()-1)[1]) {
            out.get(out.size()-1)[1] = Math.max(out.get(out.size()-1)[1], cur[1]);
        } else {
            out.add(cur.clone());
        }
    }
    return out.toArray(new int[0][]);
}
```

**Rust:**
```rust
fn merge_intervals(mut iv: Vec<(i64, i64)>) -> Vec<(i64, i64)> {
    iv.sort();
    let mut out: Vec<(i64, i64)> = Vec::new();
    for cur in iv {
        if let Some(last) = out.last_mut() {
            if cur.0 <= last.1 { last.1 = last.1.max(cur.1); continue; }
        }
        out.push(cur);
    }
    out
}
```

---

## P20 — K-th largest element (quickselect, average O(n))

**Problem.** Find the k-th largest in `a[0..n)`.

**Approach.** Quickselect: partition around a pivot; recurse only into the side containing the answer. Average O(n), worst O(n²) (mitigate with random pivot).

**Java (using `nth_element`-style partition with random pivot):**
```java
import java.util.*;

static int kthLargest(int[] a, int k) {
    int target = a.length - k;          // index in sorted ascending
    int lo = 0, hi = a.length - 1;
    Random rng = new Random(42);
    while (lo < hi) {
        int p = lo + rng.nextInt(hi - lo + 1);
        int pi = partition(a, lo, hi, p);
        if (pi == target) return a[pi];
        else if (pi < target) lo = pi + 1;
        else hi = pi - 1;
    }
    return a[lo];
}
static int partition(int[] a, int lo, int hi, int p) {
    int pivot = a[p];
    swap(a, p, hi);
    int store = lo;
    for (int i = lo; i < hi; i++) if (a[i] < pivot) swap(a, i, store++);
    swap(a, store, hi);
    return store;
}
static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

**Rust:**
```rust
fn kth_largest(a: &mut [i64], k: usize) -> i64 {
    let target = a.len() - k;
    let (mut lo, mut hi) = (0usize, a.len() - 1);
    let mut state: u64 = 12345;
    let mut rand = || { state ^= state << 13; state ^= state >> 7; state ^= state << 17; state };
    while lo < hi {
        let p = lo + (rand() as usize) % (hi - lo + 1);
        let pi = partition(a, lo, hi, p);
        if pi == target { return a[pi]; }
        else if pi < target { lo = pi + 1; }
        else { hi = pi - 1; }
    }
    a[lo]
}
fn partition(a: &mut [i64], lo: usize, hi: usize, p: usize) -> usize {
    let pivot = a[p];
    a.swap(p, hi);
    let mut store = lo;
    for i in lo..hi { if a[i] < pivot { a.swap(i, store); store += 1; } }
    a.swap(store, hi);
    store
}
```

For competitive use, you can almost always sort and index in O(n log n). Quickselect matters when `n` is huge or you'll do many "k-th" queries.

---

## Suggested practice on Codeforces

- 4A — Watermelon
- 50A — Domino piling
- 339A — Helpful Maths
- 705A — Hulk
- 1352A — Sum of Round Numbers
- 1B — Spreadsheets *(harder, indexing-heavy)*
- 1A — Theatre Square
- 71A — Way Too Long Words
- 158A — Next Round
- 467A — George and Accommodation
- 1097B — Petr and a Combination Lock *(bitmask + array)*

Once you can do all 20 problems above + a handful of CF "1000–1300 rated" problems comfortably, move on.

---

**Next:** [02-strings](../02-strings/)
