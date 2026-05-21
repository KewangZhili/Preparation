# 29 — DP on Strings — Problems

---

## P1 — Edit distance

(See README.)

---

## P2 — Longest palindromic subsequence

(See README.)

---

## P3 — Min cuts to palindrome partition

**Problem.** Min cuts so each substring is a palindrome.

**Approach.** Two-stage DP. First, `pal[l][r]` = is `s[l..r]` a palindrome. Then `cut[i]` = min cuts for `s[0..i]`.

```java
int n = s.length();
boolean[][] pal = new boolean[n][n];
for (int i = 0; i < n; i++) pal[i][i] = true;
for (int len = 2; len <= n; len++)
    for (int l = 0; l + len - 1 < n; l++) {
        int r = l + len - 1;
        pal[l][r] = s.charAt(l) == s.charAt(r) && (len == 2 || pal[l+1][r-1]);
    }
int[] cut = new int[n + 1];
for (int i = 1; i <= n; i++) {
    cut[i] = Integer.MAX_VALUE;
    for (int j = 0; j < i; j++) {
        if (pal[j][i-1]) cut[i] = Math.min(cut[i], (j == 0 ? 0 : cut[j] + 1));
    }
}
return cut[n];
```

LeetCode 132.

---

## P4 — Distinct subsequences

(See README.)

---

## P5 — Wildcard matching

```java
boolean isMatchWild(String s, String p) {
    int n = s.length(), m = p.length();
    boolean[][] dp = new boolean[n + 1][m + 1];
    dp[0][0] = true;
    for (int j = 1; j <= m; j++) if (p.charAt(j-1) == '*') dp[0][j] = dp[0][j-1];
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            if (p.charAt(j-1) == '*') dp[i][j] = dp[i-1][j] || dp[i][j-1];
            else if (p.charAt(j-1) == '?' || p.charAt(j-1) == s.charAt(i-1))
                dp[i][j] = dp[i-1][j-1];
        }
    return dp[n][m];
}
```

LeetCode 44.

---

## Practice

- LeetCode 5, 10, 44, 72, 115, 132, 516, 583, 712, 1143, 1312
- CF Round 596 / 600+ — string DP problems
- AtCoder Educational DP Contest F (LCS)

---

**Next:** [30-dp-optimizations](../30-dp-optimizations/)
