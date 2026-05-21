# 25 — Classical DP — Problems

---

## P1 — LCS

(See README.)

---

## P2 — Edit distance

(See README.)

---

## P3 — 0/1 knapsack

(See README.)

---

## P4 — Subset sum / partition

**Problem.** Can `a[]` be partitioned into two subsets with equal sum?

**Approach.** Total `S` must be even. Then check if any subset has sum `S/2`.

```java
boolean canPartition(int[] a) {
    int total = 0;
    for (int x : a) total += x;
    if (total % 2 != 0) return false;
    int target = total / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int x : a) {
        for (int s = target; s >= x; s--) {
            dp[s] = dp[s] || dp[s - x];
        }
    }
    return dp[target];
}
```

---

## P5 — Word break

**Problem.** String `s`, dict of words. Can `s` be split into dict words?

```java
boolean wordBreak(String s, List<String> dict) {
    HashSet<String> set = new HashSet<>(dict);
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;
    for (int i = 1; i <= s.length(); i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && set.contains(s.substring(j, i))) { dp[i] = true; break; }
        }
    }
    return dp[s.length()];
}
```

---

## P6 — Unique paths in grid

```java
int uniquePaths(int R, int C) {
    int[][] dp = new int[R][C];
    for (int r = 0; r < R; r++) dp[r][0] = 1;
    for (int c = 0; c < C; c++) dp[0][c] = 1;
    for (int r = 1; r < R; r++)
        for (int c = 1; c < C; c++)
            dp[r][c] = dp[r-1][c] + dp[r][c-1];
    return dp[R-1][C-1];
}
```

(Combinatorial closed form: `C(R+C-2, R-1)`.)

---

## P7 — Number of BSTs (Catalan)

```java
int numTrees(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 1;
    for (int i = 1; i <= n; i++)
        for (int j = 0; j < i; j++)
            dp[i] += dp[j] * dp[i - 1 - j];
    return dp[n];
}
```

---

## P8 — Stock problems (multiple transactions)

(See README.)

---

## Practice

- LeetCode 1143, 72, 416, 494, 322, 518, 139, 64, 62, 63, 96, 188, 309 (with cooldown), 714 (with fee), 718, 354
- CF Edu DP — Atcoder Educational DP Contest A–Z
- CF 977F (LIS variant), 1077F2, 1132B
- CF 1141F2 — Same Sum Blocks (offline DP)

---

**Next:** [26-dp-on-trees](../26-dp-on-trees/)
