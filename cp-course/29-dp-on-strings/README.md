# 29 — DP on Strings

> Goal: master the canonical string DPs — LCS, edit distance, palindrome partitioning, regex matching — and recognize their variants.

---

## 1. The shape

Most string DPs have state `(i, j)` representing prefixes of two strings, or `(l, r)` representing a substring.

Common transitions:
- Match → reduce both indices.
- Mismatch / skip → reduce one index.
- Replace / insert / delete → cost 1 + smaller subproblem.

---

## 2. Standard DPs

### 2.1 LCS — Longest Common Subsequence

(Already shown in [25-dp-classical](../25-dp-classical/).)

```java
int[][] dp = new int[n + 1][m + 1];
for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
        if (s.charAt(i-1) == t.charAt(j-1)) dp[i][j] = dp[i-1][j-1] + 1;
        else dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
```

### 2.2 Edit distance (Levenshtein)

(Already shown in [25-dp-classical](../25-dp-classical/).)

### 2.3 Longest palindromic subsequence

State: `(l, r)` over the string. Transition: if `s[l] == s[r]`, `dp[l][r] = 2 + dp[l+1][r-1]`; else `dp[l][r] = max(dp[l+1][r], dp[l][r-1])`.

```java
int n = s.length();
int[][] dp = new int[n][n];
for (int i = 0; i < n; i++) dp[i][i] = 1;
for (int len = 2; len <= n; len++)
    for (int l = 0; l + len - 1 < n; l++) {
        int r = l + len - 1;
        if (s.charAt(l) == s.charAt(r)) dp[l][r] = (len == 2 ? 2 : 2 + dp[l+1][r-1]);
        else dp[l][r] = Math.max(dp[l+1][r], dp[l][r-1]);
    }
return dp[0][n-1];
```

### 2.4 Longest palindromic substring (DP)

State: `dp[l][r]` = `s[l..r]` is a palindrome (boolean).
```java
boolean[][] dp = new boolean[n][n];
int bestL = 0, bestLen = 1;
for (int i = 0; i < n; i++) dp[i][i] = true;
for (int len = 2; len <= n; len++)
    for (int l = 0; l + len - 1 < n; l++) {
        int r = l + len - 1;
        if (s.charAt(l) == s.charAt(r) && (len == 2 || dp[l+1][r-1])) {
            dp[l][r] = true;
            if (len > bestLen) { bestL = l; bestLen = len; }
        }
    }
return s.substring(bestL, bestL + bestLen);
```

(Expand-around-center is also O(n²) and uses O(1) space — see [02-strings](../02-strings/problems.md).)

### 2.5 Min insertions to make palindrome = `n - LPS(s)`

Insertions = total length minus longest palindromic subsequence.

### 2.6 Distinct subsequences of `s` equal to `t`

```java
int distinctSub(String s, String t) {
    int n = s.length(), m = t.length();
    long[][] dp = new long[n + 1][m + 1];
    for (int i = 0; i <= n; i++) dp[i][0] = 1;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            dp[i][j] = dp[i-1][j];
            if (s.charAt(i-1) == t.charAt(j-1)) dp[i][j] += dp[i-1][j-1];
        }
    return (int) dp[n][m];
}
```

### 2.7 Regex matching (`.` and `*`)

```java
boolean isMatch(String s, String p) {
    int n = s.length(), m = p.length();
    boolean[][] dp = new boolean[n + 1][m + 1];
    dp[0][0] = true;
    for (int j = 2; j <= m; j++)
        if (p.charAt(j-1) == '*') dp[0][j] = dp[0][j-2];
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            if (p.charAt(j-1) == '*') {
                dp[i][j] = dp[i][j-2];
                if (p.charAt(j-2) == '.' || p.charAt(j-2) == s.charAt(i-1))
                    dp[i][j] = dp[i][j] || dp[i-1][j];
            } else if (p.charAt(j-1) == '.' || p.charAt(j-1) == s.charAt(i-1)) {
                dp[i][j] = dp[i-1][j-1];
            }
        }
    return dp[n][m];
}
```

LeetCode 10. The most-feared interview DP.

---

## 3. Aspects to know

- [x] LCS, LCS-with-reconstruction
- [x] Edit distance
- [x] Longest palindromic subsequence
- [x] Longest palindromic substring (DP and expand-around-center)
- [x] Min insertions to palindrome
- [x] Distinct subsequences
- [x] Regex matching
- [x] Wildcard matching (with `?` and `*`)
- [x] Word break (in [25](../25-dp-classical/))
- [x] Palindrome partitioning (min cuts)

---

**Next:** [problems.md](./problems.md), then [30-dp-optimizations](../30-dp-optimizations/).
