# 04 — Stacks and Monotonic Stacks — Problems

---

## P1 — Valid parentheses (multi-bracket)

(Already in [02-strings](../02-strings/problems.md), included here too — canonical stack problem.)

```java
static boolean valid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.isEmpty()) return false;
            char t = st.pop();
            if ((c == ')' && t != '(') || (c == ']' && t != '[') || (c == '}' && t != '{')) return false;
        }
    }
    return st.isEmpty();
}
```

---

## P2 — Next greater element

See README. Java + Rust given.

---

## P3 — Stock span problem

**Problem.** For each day, the span = number of consecutive days *up to and including today* with price `<=` today's.

**Approach.** Monotonic stack of (index, price). When a new price is `>=` top, pop and accumulate span.

**Java:**
```java
static int[] stockSpan(int[] price) {
    int n = price.length;
    int[] span = new int[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && price[st.peek()] <= price[i]) st.pop();
        span[i] = st.isEmpty() ? i + 1 : i - st.peek();
        st.push(i);
    }
    return span;
}
```

**Rust:**
```rust
fn stock_span(p: &[i64]) -> Vec<i64> {
    let n = p.len();
    let mut span = vec![0i64; n];
    let mut st: Vec<usize> = Vec::new();
    for i in 0..n {
        while let Some(&t) = st.last() { if p[t] <= p[i] { st.pop(); } else { break; } }
        span[i] = match st.last() {
            None => (i + 1) as i64,
            Some(&t) => (i - t) as i64,
        };
        st.push(i);
    }
    span
}
```

---

## P4 — Largest rectangle in histogram

See README.

---

## P5 — Maximal rectangle in binary matrix

**Problem.** Binary matrix `m[r][c]`. Find the largest rectangle of all 1s.

**Approach.** For each row, build a histogram of consecutive 1s in each column up to that row. Apply largest-rectangle to each histogram. O(R * C).

**Java:**
```java
static long maximalRect(int[][] m) {
    if (m.length == 0) return 0;
    int R = m.length, C = m[0].length;
    int[] h = new int[C];
    long best = 0;
    for (int r = 0; r < R; r++) {
        for (int c = 0; c < C; c++) h[c] = m[r][c] == 1 ? h[c] + 1 : 0;
        best = Math.max(best, largestRectangle(h));
    }
    return best;
}
// largestRectangle from README
```

---

## P6 — Sum of subarray minimums

**Problem.** Sum over every contiguous subarray of its minimum. Mod 1e9+7.

**Approach.** For each `a[i]`, count subarrays in which it's the min. Use monotonic stacks for left strictly-smaller, right smaller-or-equal (for tie-breaking).

**Java:**
```java
static int sumSubMin(int[] a) {
    final int MOD = 1_000_000_007;
    int n = a.length;
    int[] L = new int[n], R = new int[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && a[st.peek()] >= a[i]) st.pop();   // strict left
        L[i] = st.isEmpty() ? -1 : st.peek();
        st.push(i);
    }
    st.clear();
    for (int i = n - 1; i >= 0; i--) {
        while (!st.isEmpty() && a[st.peek()] > a[i]) st.pop();   // non-strict right
        R[i] = st.isEmpty() ? n : st.peek();
        st.push(i);
    }
    long ans = 0;
    for (int i = 0; i < n; i++) {
        long cnt = (long)(i - L[i]) * (R[i] - i) % MOD;
        ans = (ans + cnt * a[i]) % MOD;
    }
    return (int) ans;
}
```

(Rust analog is mechanical.)

---

## P7 — Trapping rain water — stack approach

(Two-pointer was given in [01-arrays](../01-arrays/problems.md). Stack version below — useful as a pattern.)

**Java:**
```java
static long trapStack(int[] h) {
    Deque<Integer> st = new ArrayDeque<>();
    long total = 0;
    for (int i = 0; i < h.length; i++) {
        while (!st.isEmpty() && h[i] > h[st.peek()]) {
            int bot = st.pop();
            if (st.isEmpty()) break;
            int left = st.peek();
            int width = i - left - 1;
            int height = Math.min(h[i], h[left]) - h[bot];
            total += (long) width * height;
        }
        st.push(i);
    }
    return total;
}
```

---

## Practice list

- LeetCode 20, 84, 85, 496, 503 (next greater II — circular), 84, 907, 901, 739
- CF 5C — Longest regular bracket sequence
- CF 1095E — bracket-flip variants
- CF 1313C — Skyscrapers (mono-stack on both sides)
- CF 1108D — Diverse Garland (stack-ish)
- CF 1156D / 1119D variants

---

**Next:** [05-queues-deques](../05-queues-deques/)
