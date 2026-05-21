# 21 — Recursion / Backtracking — Problems

---

## P1 — Subsets (power set)

(See README.)

```rust
fn subsets(a: &[i64]) -> Vec<Vec<i64>> {
    let n = a.len();
    let mut out = Vec::new();
    for mask in 0..(1u32 << n) {
        let mut cur = Vec::new();
        for i in 0..n { if mask & (1 << i) != 0 { cur.push(a[i]); } }
        out.push(cur);
    }
    out
}
```

---

## P2 — Combinations: C(n, k)

(See README.)

---

## P3 — Permutations

(See README.)

---

## P4 — Word search in grid

**Problem.** Grid of letters; word `w`. Is the word a path in the grid (4-connected, no reuse)?

```java
char[][] g; int R, C; String w;
boolean exist(char[][] grid, String word) {
    g = grid; R = g.length; C = g[0].length; w = word;
    for (int r = 0; r < R; r++)
        for (int c = 0; c < C; c++)
            if (dfs(r, c, 0)) return true;
    return false;
}
boolean dfs(int r, int c, int idx) {
    if (idx == w.length()) return true;
    if (r < 0 || r >= R || c < 0 || c >= C) return false;
    if (g[r][c] != w.charAt(idx)) return false;
    char saved = g[r][c]; g[r][c] = '#';                        // mark visited
    boolean found = dfs(r+1, c, idx+1) || dfs(r-1, c, idx+1)
                 || dfs(r, c+1, idx+1) || dfs(r, c-1, idx+1);
    g[r][c] = saved;
    return found;
}
```

---

## P5 — Generate parentheses

**Problem.** Given `n`, return all valid combinations of `n` pairs of parentheses.

```java
void gen(int n, int open, int close, StringBuilder cur, List<String> out) {
    if (cur.length() == 2 * n) { out.add(cur.toString()); return; }
    if (open < n) { cur.append('('); gen(n, open+1, close, cur, out); cur.deleteCharAt(cur.length()-1); }
    if (close < open) { cur.append(')'); gen(n, open, close+1, cur, out); cur.deleteCharAt(cur.length()-1); }
}
```

---

## P6 — Combination sum (target sum from a candidate set, with reuse)

```java
void combinationSum(int[] cand, int idx, int target, List<Integer> cur, List<List<Integer>> out) {
    if (target == 0) { out.add(new ArrayList<>(cur)); return; }
    if (idx == cand.length || target < 0) return;
    cur.add(cand[idx]);
    combinationSum(cand, idx, target - cand[idx], cur, out);     // reuse this candidate
    cur.remove(cur.size() - 1);
    combinationSum(cand, idx + 1, target, cur, out);             // skip
}
```

---

## P7 — N-Queens

(See README.)

---

## P8 — Sudoku solver

```java
boolean solve(char[][] b) {
    for (int r = 0; r < 9; r++)
        for (int c = 0; c < 9; c++)
            if (b[r][c] == '.') {
                for (char d = '1'; d <= '9'; d++) {
                    if (isValid(b, r, c, d)) {
                        b[r][c] = d;
                        if (solve(b)) return true;
                        b[r][c] = '.';
                    }
                }
                return false;
            }
    return true;
}
boolean isValid(char[][] b, int r, int c, char d) {
    for (int i = 0; i < 9; i++) {
        if (b[r][i] == d) return false;
        if (b[i][c] == d) return false;
        if (b[3*(r/3)+i/3][3*(c/3)+i%3] == d) return false;
    }
    return true;
}
```

---

## Practice

- LeetCode 78, 90, 46, 47, 39, 40, 22, 51, 37, 79, 131, 17 (phone), 89 (gray code)
- CF 4D, 4B (recursion + memo)
- USACO Bronze / Silver search problems

---

**Next:** [22-divide-and-conquer](../22-divide-and-conquer/)
