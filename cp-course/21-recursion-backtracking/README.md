# 21 — Recursion and Backtracking

> Goal: enumerate combinations / permutations / subsets / paths systematically. Backtracking explores a *decision tree* with pruning.

---

## 1. Recursion fundamentals

A recursive function:
- Has a **base case** (terminate / return).
- Reduces to a **smaller subproblem**.

Trivial example:
```java
int sum(int n) { return n <= 0 ? 0 : n + sum(n - 1); }
```

Recursion is just a function calling itself; the call stack holds the in-progress frames.

**Stack depth limit**: ~10⁴ in Java by default; ~10⁵ in Rust. Beyond that → stack overflow. (See [00-getting-started](../00-getting-started/) for stack-size workarounds.)

---

## 2. Backtracking — the template

```
backtrack(state):
    if state is a goal: record / output
    for each choice in choices(state):
        apply(choice)
        backtrack(new_state)
        undo(choice)        ← the "back" in backtracking
```

The "undo" step is what makes it backtracking: explore one branch, undo, try the next.

Common pruning techniques:
- **Bound + early exit**: if the current partial cost already exceeds the best, abandon.
- **Constraint propagation**: pick the most-constrained variable first (e.g. fewest options in Sudoku).
- **Symmetry breaking**: avoid generating equivalent permutations.

---

## 3. Generate all subsets (power set)

**Method 1 — recursion + include/exclude.**

```java
void subsets(int[] a, int i, List<Integer> cur, List<List<Integer>> out) {
    if (i == a.length) { out.add(new ArrayList<>(cur)); return; }
    subsets(a, i + 1, cur, out);                    // exclude
    cur.add(a[i]);
    subsets(a, i + 1, cur, out);                    // include
    cur.remove(cur.size() - 1);
}
```

**Method 2 — bitmask iteration (more compact, no recursion).**

```java
int n = a.length;
List<List<Integer>> out = new ArrayList<>();
for (int mask = 0; mask < (1 << n); mask++) {
    List<Integer> cur = new ArrayList<>();
    for (int i = 0; i < n; i++)
        if ((mask & (1 << i)) != 0) cur.add(a[i]);
    out.add(cur);
}
```

Use bitmask iteration when `n ≤ 20` (so `2^n` fits in `int`).

---

## 4. Permutations

```java
void permute(int[] a, int idx, List<List<Integer>> out) {
    if (idx == a.length) {
        List<Integer> cur = new ArrayList<>();
        for (int x : a) cur.add(x);
        out.add(cur);
        return;
    }
    for (int i = idx; i < a.length; i++) {
        swap(a, idx, i);
        permute(a, idx + 1, out);
        swap(a, idx, i);
    }
}
```

For `n ≤ 8` or so, you can enumerate all `n!` permutations.

For unique permutations of arrays with duplicates, sort and skip when `a[i] == a[i-1]` and you'd be re-trying:

```java
void permuteUnique(int[] a, boolean[] used, List<Integer> cur, List<List<Integer>> out) {
    if (cur.size() == a.length) { out.add(new ArrayList<>(cur)); return; }
    for (int i = 0; i < a.length; i++) {
        if (used[i]) continue;
        if (i > 0 && a[i] == a[i - 1] && !used[i - 1]) continue;
        used[i] = true; cur.add(a[i]);
        permuteUnique(a, used, cur, out);
        used[i] = false; cur.remove(cur.size() - 1);
    }
}
```

(Sort `a` first.)

---

## 5. Combinations of size K

```java
void combine(int n, int k, int start, List<Integer> cur, List<List<Integer>> out) {
    if (cur.size() == k) { out.add(new ArrayList<>(cur)); return; }
    // Pruning: not enough elements left
    int need = k - cur.size();
    int avail = n - start + 1;
    if (avail < need) return;
    for (int i = start; i <= n; i++) {
        cur.add(i);
        combine(n, k, i + 1, cur, out);
        cur.remove(cur.size() - 1);
    }
}
```

---

## 6. N-Queens (classic backtracking)

```java
int total;
boolean[] cols, diag1, diag2;

int totalNQueens(int n) {
    cols = new boolean[n];
    diag1 = new boolean[2 * n];
    diag2 = new boolean[2 * n];
    total = 0;
    place(0, n);
    return total;
}
void place(int row, int n) {
    if (row == n) { total++; return; }
    for (int c = 0; c < n; c++) {
        if (cols[c] || diag1[row + c] || diag2[row - c + n]) continue;
        cols[c] = diag1[row + c] = diag2[row - c + n] = true;
        place(row + 1, n);
        cols[c] = diag1[row + c] = diag2[row - c + n] = false;
    }
}
```

The diagonal indexing `row + c` and `row - c + n` is the canonical trick.

---

## 7. Sudoku solver, word search, expression evaluation

These all follow the same template: DFS with pruning, undo on backtrack. Module is in [problems.md](./problems.md).

---

## 8. When to memoize (and become DP)

If your recursion has overlapping subproblems (same state visited many times), add a memo table — and you've turned it into DP. See [24-dp-introduction](../24-dp-introduction/).

A signal: if you write `f(i, j, ...)` and the same `(i, j, ...)` is reached via many paths, memoize.

---

## 9. Iterative DFS

For deep recursion in Java (which has limited default stack), convert to iterative DFS using an explicit `Deque`. Or run on a separate thread with a bigger stack.

---

## 10. Aspects to know

- [x] Recursion mental model + stack depth limits
- [x] Backtracking template
- [x] Power set (recursion + bitmask)
- [x] Permutations (with and without duplicates)
- [x] Combinations of size K
- [x] N-Queens
- [x] Sudoku
- [x] Word search in grid
- [x] Expression / parenthesis enumeration
- [x] Pruning techniques
- [x] When to convert to DP (overlapping subproblems)

---

**Next:** [problems.md](./problems.md), then [22-divide-and-conquer](../22-divide-and-conquer/).
