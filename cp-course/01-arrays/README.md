# 01 — Arrays

> Goal: master the most fundamental data structure. Arrays are the bedrock — every later DS sits on top of them in some form.

---

## 1. What an array is

An array is a contiguous block of memory holding `n` elements of the same type, accessed by integer index `0..n-1`.

Operational properties:
- **Random access**: read/write any index in O(1).
- **Fixed size**: classical arrays don't grow. (Java `int[]`, Rust `[T; N]`.)
- **Dynamic-array variants**: `ArrayList<T>` (Java), `Vec<T>` (Rust). Amortized O(1) append.
- **Cache-friendly**: contiguous → sequential scans hit CPU cache. Linked structures don't.

In CP, "array" almost always means `int[]` / `long[]` / `Vec<i64>`. Use primitives in Java to avoid boxing overhead.

---

## 2. Standard array operations + complexity

| Op | Java (`int[]` / `ArrayList`) | Rust (`Vec<i64>`) | Time |
|---|---|---|---|
| Index access | `a[i]` | `a[i]` | O(1) |
| Update | `a[i] = x` | `a[i] = x` | O(1) |
| Length | `a.length` / `list.size()` | `a.len()` | O(1) |
| Append | `list.add(x)` | `a.push(x)` | amortized O(1) |
| Insert at `i` | `list.add(i, x)` | `a.insert(i, x)` | O(n) |
| Remove at `i` | `list.remove(i)` | `a.remove(i)` | O(n) |
| Linear search | for-loop | for-loop | O(n) |
| Sort | `Arrays.sort(a)` | `a.sort_unstable()` | O(n log n) |
| Binary search (sorted) | `Arrays.binarySearch(a, x)` | `a.binary_search(&x)` | O(log n) |

---

## 3. Patterns specific to arrays

### 3.1 Sliding-window aggregates

Many problems can be reduced to "for each window of length k, compute X". Covered in module [19](../19-sliding-window/).

### 3.2 Prefix sums

`pref[i] = a[0] + a[1] + ... + a[i-1]`. Range sum `a[l..r)` = `pref[r] - pref[l]`. O(1) range sum after O(n) prep. Module [20](../20-prefix-sums-difference/).

### 3.3 Difference arrays

For range increments: `diff[l] += v; diff[r+1] -= v;`. Final array = prefix sum of diff. Module [20](../20-prefix-sums-difference/).

### 3.4 Two pointers / sliding window

When the array is sorted (or has monotone structure), two pointers replaces a nested loop and turns O(n²) into O(n). Modules [18](../18-two-pointers/), [19](../19-sliding-window/).

### 3.5 Sweep

Sort events; process in order; maintain a running aggregate. The general framework underneath sweep-line algorithms (interval scheduling, events).

### 3.6 Coordinate compression

When values are up to `10^9` but only `n ≤ 10^5` distinct ones appear, map them to `0..k-1`:

Java:
```java
int[] sorted = a.clone();
Arrays.sort(sorted);
int k = 0;
int[] uniq = new int[n];
for (int x : sorted) if (k == 0 || uniq[k-1] != x) uniq[k++] = x;
// now binary-search uniq[0..k) to map a[i] -> index
for (int i = 0; i < n; i++) a[i] = Arrays.binarySearch(uniq, 0, k, a[i]);
```

Rust:
```rust
let mut sorted = a.clone();
sorted.sort_unstable();
sorted.dedup();
for x in &mut a { *x = sorted.binary_search(x).unwrap() as i64; }
```

Used heavily before BIT / segment tree on values.

---

## 4. Java specifics

- **Always use `int[]` / `long[]`**, not `ArrayList<Integer>`, for primitive performance unless you genuinely need dynamic resize.
- **`Arrays.sort(int[])`** has O(n²) worst case (anti-quicksort attacks). For adversarial input, shuffle first or sort `Integer[]`. (See [00-getting-started](../00-getting-started/).)
- **`Arrays.copyOfRange(a, lo, hi)`** for slicing.
- **`Arrays.fill(a, x)`** for resetting.
- **`Arrays.toString(a)`** for debug printing.
- **`Arrays.stream(a).sum()`** works but is slower than a hand for-loop. Avoid in tight code.

---

## 5. Rust specifics

- **`Vec<i64>`** is the workhorse.
- **`vec![0; n]`** for an n-element zero vector.
- **Slice via `&a[l..r]`** — no copy, just a view.
- **`a.iter()`** for `&T`, `a.iter_mut()` for `&mut T`, `a.into_iter()` to consume.
- **`.sort_unstable()`** unless you need stable.
- **Indexing requires `usize`.** `a[i as usize]` if `i: i32`.

---

## 6. Common pitfalls

- **Off-by-one in indexes.** Always reason about whether `r` is inclusive or exclusive. Rust `..r` and Java's `binarySearch` use exclusive `r`. Be consistent.
- **Sorting then forgetting** the sorted version doesn't match positions in the original. Save indices if you need them: `(value, original_index)`.
- **Integer overflow on sums.** `int[]` of `10^5` values up to `10^9` sums up to `10^14`. Use `long`.
- **Sorting + greedy without proof.** Greedy on sorted arrays is the most common DPS-style trap; works in some problems, fails in others. Module [23](../23-greedy/) goes deep.

---

## 7. Aspects to know — the A-Z

To call yourself "comfortable with arrays" for CP:

- [x] Read / write / scan
- [x] Sort + sort by custom comparator (Java `Comparator`, Rust `sort_by_key`)
- [x] Stable vs unstable sort
- [x] Binary search on a sorted array (and `lower_bound` / `upper_bound`)
- [x] Prefix sums (1D)
- [x] 2D prefix sums for matrices
- [x] Difference arrays (1D + 2D)
- [x] Two pointers (sorted + monotone)
- [x] Sliding window
- [x] Coordinate compression
- [x] Counting / bucket sort when range is small
- [x] Subarray-sum-equals-K (via prefix sums + hash map)
- [x] Reverse / rotate
- [x] In-place partition
- [x] Kadane's algorithm (max subarray sum)
- [x] Stock-buy-sell variants
- [x] Dutch national flag
- [x] Median maintenance (covered in [07](../07-heaps-priority-queue/))
- [x] Inversions counting (via merge sort, [22](../22-divide-and-conquer/))
- [x] Range query data structures (segment tree / BIT — [13](../13-segment-trees/), [14](../14-fenwick-trees/))

---

## 8. Try this (before reading [problems.md](./problems.md))

1. Sum of an array, by reading n then n integers. (Trivial — confirms your I/O works.)
2. Reverse an array in place.
3. Find the max element.
4. Read two arrays of size n; merge them like merge sort's merge step.
5. Given an array, count pairs (i, j) with i < j and a[i] + a[j] == k. Naive O(n²) first. Optimize using a hash map to O(n).

Once those feel easy, read [problems.md](./problems.md) for ~20 standard problems with full solutions in Java and Rust.

---

**Next:** [problems.md](./problems.md), then [02-strings](../02-strings/).
