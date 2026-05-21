# 16 — Sorting — Problems

---

## P1 — Sort an `int[]` safely

```java
int[] a = ...;
Random rng = new Random(42);
for (int i = a.length - 1; i > 0; i--) {
    int j = rng.nextInt(i + 1);
    int t = a[i]; a[i] = a[j]; a[j] = t;
}
Arrays.sort(a);
```

```rust
let mut a: Vec<i64> = ...;
a.sort_unstable();
```

---

## P2 — Sort by length, then lex

**Problem.** Sort strings by length ascending; ties broken by lexicographic.

```java
String[] s = ...;
Arrays.sort(s, (x, y) -> {
    int c = Integer.compare(x.length(), y.length());
    return c != 0 ? c : x.compareTo(y);
});
```

```rust
let mut s: Vec<String> = ...;
s.sort_by(|a, b| a.len().cmp(&b.len()).then(a.cmp(b)));
```

---

## P3 — Sort intervals by start; merge overlapping

(See [01-arrays](../01-arrays/problems.md) P19.)

---

## P4 — Largest number formed by concatenation

**Problem.** Given numbers, concatenate to form the largest possible number.

**Approach.** Sort with comparator: `(a, b) → b+a vs a+b`.

**Java:**
```java
String[] s = new String[a.length];
for (int i = 0; i < a.length; i++) s[i] = String.valueOf(a[i]);
Arrays.sort(s, (x, y) -> (y + x).compareTo(x + y));
StringBuilder sb = new StringBuilder();
for (String x : s) sb.append(x);
return sb.charAt(0) == '0' ? "0" : sb.toString();
```

**Rust:**
```rust
let mut s: Vec<String> = a.iter().map(|x| x.to_string()).collect();
s.sort_by(|x, y| {
    let a = format!("{}{}", y, x);
    let b = format!("{}{}", x, y);
    a.cmp(&b)
});
let r: String = s.into_iter().collect();
if r.starts_with('0') { "0".to_string() } else { r }
```

---

## P5 — Three-sum (sorted + two pointers)

**Problem.** Find all unique triples `(a, b, c)` with `a + b + c == 0`.

**Approach.** Sort. Fix `i`, two-pointer on the remaining suffix.

**Java:**
```java
List<List<Integer>> threeSum(int[] a) {
    Arrays.sort(a);
    List<List<Integer>> out = new ArrayList<>();
    for (int i = 0; i < a.length - 2; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;
        int l = i + 1, r = a.length - 1;
        while (l < r) {
            int s = a[i] + a[l] + a[r];
            if (s == 0) {
                out.add(List.of(a[i], a[l], a[r]));
                l++; r--;
                while (l < r && a[l] == a[l-1]) l++;
                while (l < r && a[r] == a[r+1]) r--;
            } else if (s < 0) l++;
            else r--;
        }
    }
    return out;
}
```

(Rust analog mechanical.)

---

## P6 — Counting sort with large n, small range

(Direct application; see README.)

---

## P7 — K-th smallest pair distance

**Problem.** Array `a`. Distance of pair (i, j) = `|a[i] - a[j]|`. Find k-th smallest distance.

**Approach.** Sort `a`. Binary search on the answer `d`: count how many pairs have distance ≤ `d` using two pointers in O(n). Total O(n log n + n log V).

**Java:**
```java
static int kthDist(int[] a, int k) {
    Arrays.sort(a);
    int n = a.length;
    int lo = 0, hi = a[n - 1] - a[0];
    while (lo < hi) {
        int mid = (lo + hi) >>> 1;
        long cnt = 0;
        int j = 0;
        for (int i = 0; i < n; i++) {
            while (j < n && a[j] - a[i] <= mid) j++;
            cnt += j - i - 1;
        }
        if (cnt >= k) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

This is the canonical "sort + binary search on the answer + two-pointer counting" pattern. It comes back constantly. See [46-binary-search-on-answer](../46-binary-search-on-answer/).

---

## Practice

- LeetCode 56, 88, 75, 215, 179, 56, 252, 253, 1481, 451, 692
- CF 977D — Divide by Three, Multiply by Two (sort by structure)
- CF 339B — Xenia and Ringroad (sort + iterate)
- CF 1093D — Beautiful Graph
- CF 524B — Lengths sort
- AtCoder ABC 174E — Logs (binary search on answer + sort)

---

**Next:** [17-binary-search](../17-binary-search/)
