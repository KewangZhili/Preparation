# 04 — Stacks and Monotonic Stacks

> Goal: master the most-asked, highest-leverage CP data structure after arrays. The plain stack is trivial; the **monotonic stack** is one of the most useful tools at the 1500–2000 level.

---

## 1. Plain stack

LIFO container. Push, pop, peek — all O(1).

| | Java | Rust |
|---|---|---|
| Type | `ArrayDeque<T>` | `Vec<T>` |
| Push | `st.push(x)` | `st.push(x)` |
| Pop | `st.pop()` | `st.pop()` |
| Peek | `st.peek()` | `st.last()` |
| Empty | `st.isEmpty()` | `st.is_empty()` |
| Size | `st.size()` | `st.len()` |

**Don't use `java.util.Stack`** — it's `synchronized` (legacy), slow. `ArrayDeque` is the right choice.

Classic uses:
- Bracket matching (problem set in [02-strings](../02-strings/)).
- Reverse traversal (push then pop).
- Iterative DFS on trees / graphs.
- Postfix expression evaluation.

---

## 2. Monotonic stack — the powerhouse

A **monotonic stack** maintains its elements in monotone order (increasing or decreasing) by popping anything that violates the order on insert.

The key insight: when you pop element `x` because `y` is being inserted (and they violate the order), you've discovered a relationship between `x` and `y`:
- For a *decreasing* stack: when `y > top`, `y` is the **next greater element** of `top`.
- For an *increasing* stack: when `y < top`, `y` is the **next smaller element** of `top`.

This solves "next/previous greater/smaller element" in O(n) — the canonical pattern for many problems.

### 2.1 Next greater element to the right (NGE)

**Problem.** For each `i`, find the smallest `j > i` such that `a[j] > a[i]`. (Or -1 if none.)

**Approach.** Walk left-to-right with a *decreasing* stack of indices. When the new element is greater than the top, the top's NGE is the current index.

**Java:**
```java
static int[] nextGreater(int[] a) {
    int n = a.length;
    int[] ans = new int[n];
    Arrays.fill(ans, -1);
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && a[st.peek()] < a[i]) {
            ans[st.pop()] = i;
        }
        st.push(i);
    }
    return ans;
}
```

**Rust:**
```rust
fn next_greater(a: &[i64]) -> Vec<i64> {
    let n = a.len();
    let mut ans = vec![-1i64; n];
    let mut st: Vec<usize> = Vec::new();
    for i in 0..n {
        while let Some(&top) = st.last() {
            if a[top] < a[i] { ans[top] = i as i64; st.pop(); }
            else { break; }
        }
        st.push(i);
    }
    ans
}
```

### 2.2 Variants

Same skeleton, different inequality:
- *Next greater* — strict `<` in the loop.
- *Next greater or equal* — `<=`.
- *Next smaller* — flip `<` to `>`.
- *Previous greater* — walk right-to-left, or use a slightly different stack discipline.

Once you internalize the pattern, it's a 10-line tool.

### 2.3 Why O(n)

Each element is pushed once and popped at most once across the whole loop. Total work O(n).

---

## 3. Largest rectangle in histogram (the canonical monotonic-stack problem)

**Problem.** Heights array `h[0..n)`. Find the largest area rectangle whose bars are entirely within the histogram.

**Approach.** For each bar `i`, find:
- `L[i]` = nearest index on the left with height `< h[i]`.
- `R[i]` = nearest index on the right with height `< h[i]`.

Width = `R[i] - L[i] - 1`. Area = `h[i] * width`. Take max.

Compute `L` and `R` with monotonic stacks. O(n).

**Java:**
```java
static long largestRectangle(int[] h) {
    int n = h.length;
    int[] L = new int[n], R = new int[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && h[st.peek()] >= h[i]) st.pop();
        L[i] = st.isEmpty() ? -1 : st.peek();
        st.push(i);
    }
    st.clear();
    for (int i = n - 1; i >= 0; i--) {
        while (!st.isEmpty() && h[st.peek()] >= h[i]) st.pop();
        R[i] = st.isEmpty() ? n : st.peek();
        st.push(i);
    }
    long best = 0;
    for (int i = 0; i < n; i++) best = Math.max(best, (long) h[i] * (R[i] - L[i] - 1));
    return best;
}
```

**Rust:**
```rust
fn largest_rectangle(h: &[i64]) -> i64 {
    let n = h.len();
    let mut l = vec![-1i64; n];
    let mut r = vec![n as i64; n];
    let mut st: Vec<usize> = Vec::new();
    for i in 0..n {
        while let Some(&t) = st.last() { if h[t] >= h[i] { st.pop(); } else { break; } }
        l[i] = st.last().map_or(-1, |&t| t as i64);
        st.push(i);
    }
    st.clear();
    for i in (0..n).rev() {
        while let Some(&t) = st.last() { if h[t] >= h[i] { st.pop(); } else { break; } }
        r[i] = st.last().map_or(n as i64, |&t| t as i64);
        st.push(i);
    }
    (0..n).map(|i| h[i] * (r[i] - l[i] - 1)).max().unwrap_or(0)
}
```

---

## 4. Sum of subarray minimums (a classical extension)

For each element `a[i]`, count subarrays in which it's the minimum. Sum `a[i] * count[i]`.

`count[i] = (i - L[i]) * (R[i] - i)` where `L[i]` = nearest *strictly smaller* on left, `R[i]` = nearest *smaller-or-equal* on right (one strict to break ties without double-counting).

This is the technique behind LeetCode 907 / many CF problems.

---

## 5. Aspects to know

- [x] Plain stack: push / pop / peek
- [x] Iterative DFS
- [x] Bracket matching
- [x] Postfix evaluation
- [x] Next greater / smaller (left and right)
- [x] Largest rectangle in histogram
- [x] Sum of subarray minimums / maximums
- [x] Stock span problem
- [x] Trapping rain water (alternative O(n) stack approach)
- [x] Maximal rectangle in binary matrix (one row at a time + histogram)

---

**Next:** [problems.md](./problems.md), then [05-queues-deques](../05-queues-deques/).
