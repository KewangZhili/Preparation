# 25 — Classical DP

> Goal: have the canonical DP formulations memorized. These show up endlessly.

---

## 1. The list

The standard DPs every CP-er must know (and most are linked to specific problems below):

| Pattern | State | Transition |
|---|---|---|
| **Fibonacci-style** | `i` | `dp[i] = f(dp[i-1], dp[i-2], ...)` |
| **House Robber** | `i` | `dp[i] = max(dp[i-1], dp[i-2] + a[i])` |
| **LIS (O(n²) / O(n log n))** | `i` | `dp[i] = 1 + max(dp[j] for j<i, a[j]<a[i])` |
| **0/1 Knapsack** | `(i, w)` | take or skip item i |
| **Unbounded knapsack** | `w` | `dp[w] = max(dp[w-c] + v_c for c)` |
| **Subset sum / partition** | `w` | `dp[w] |= dp[w-a[i]]` |
| **Coin change (min/ways)** | `amount` | min/sum over coin choices |
| **LCS** | `(i, j)` | match → +1; else max of skip-one |
| **Edit distance** | `(i, j)` | insert / delete / replace |
| **Matrix chain mult** | `(l, r)` | `min over k of dp[l][k] + dp[k+1][r] + cost(l, k, r)` |
| **Min path sum** | `(r, c)` | `m[r][c] + min(dp[r-1][c], dp[r][c-1])` |
| **Stock buy/sell variants** | varies | `(i, holding, transactions)` |
| **Catalan-style** | `n` | `c[n] = sum(c[i] * c[n-1-i] for i)` |

Modules 26-30 cover specialized DP forms (trees, bitmasks, digits, strings, optimizations).

---

## 2. Worked: 0/1 knapsack with reconstruction

```java
int n = items.length;
int[][] dp = new int[n + 1][W + 1];
for (int i = 1; i <= n; i++) {
    int w = items[i-1][0], v = items[i-1][1];
    for (int c = 0; c <= W; c++) {
        dp[i][c] = dp[i-1][c];
        if (c >= w) dp[i][c] = Math.max(dp[i][c], dp[i-1][c-w] + v);
    }
}
int answer = dp[n][W];

// Reconstruct chosen items
List<Integer> chosen = new ArrayList<>();
int c = W;
for (int i = n; i >= 1; i--) {
    if (dp[i][c] != dp[i-1][c]) {
        chosen.add(i - 1);
        c -= items[i-1][0];
    }
}
```

Reconstruction follows the same DP backwards — at each step ask "was item i taken?" by comparing.

---

## 3. Worked: Longest common subsequence with reconstruction

```java
int[][] dp = new int[n + 1][m + 1];
for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
        if (s.charAt(i-1) == t.charAt(j-1)) dp[i][j] = dp[i-1][j-1] + 1;
        else dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
int len = dp[n][m];

// Reconstruct
StringBuilder sb = new StringBuilder();
int i = n, j = m;
while (i > 0 && j > 0) {
    if (s.charAt(i-1) == t.charAt(j-1)) { sb.append(s.charAt(i-1)); i--; j--; }
    else if (dp[i-1][j] >= dp[i][j-1]) i--;
    else j--;
}
sb.reverse();
String lcs = sb.toString();
```

---

## 4. Worked: Edit distance

```java
int editDistance(String s, String t) {
    int n = s.length(), m = t.length();
    int[][] dp = new int[n+1][m+1];
    for (int i = 0; i <= n; i++) dp[i][0] = i;
    for (int j = 0; j <= m; j++) dp[0][j] = j;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            if (s.charAt(i-1) == t.charAt(j-1)) dp[i][j] = dp[i-1][j-1];
            else dp[i][j] = 1 + Math.min(dp[i-1][j-1], Math.min(dp[i-1][j], dp[i][j-1]));
    return dp[n][m];
}
```

---

## 5. Worked: Matrix chain multiplication

For matrices `A_1 .. A_n` with dims `p[i-1] × p[i]`. Find min number of scalar multiplications.

```java
int[][] dp = new int[n+1][n+1];
for (int len = 2; len <= n; len++) {
    for (int l = 1; l + len - 1 <= n; l++) {
        int r = l + len - 1;
        dp[l][r] = Integer.MAX_VALUE;
        for (int k = l; k < r; k++) {
            dp[l][r] = Math.min(dp[l][r], dp[l][k] + dp[k+1][r] + p[l-1] * p[k] * p[r]);
        }
    }
}
```

The "interval DP" pattern — iterate by length, then by start.

---

## 6. Worked: Stock problems

Best time to buy/sell with at most K transactions:

```java
int maxProfit(int K, int[] prices) {
    int n = prices.length;
    if (K >= n / 2) {
        int sum = 0;
        for (int i = 1; i < n; i++) if (prices[i] > prices[i-1]) sum += prices[i] - prices[i-1];
        return sum;
    }
    int[][] dp = new int[K+1][n];
    for (int k = 1; k <= K; k++) {
        int best = -prices[0];
        for (int i = 1; i < n; i++) {
            dp[k][i] = Math.max(dp[k][i-1], prices[i] + best);
            best = Math.max(best, dp[k-1][i] - prices[i]);
        }
    }
    return dp[K][n-1];
}
```

The `best` variable is the trick — without it, the inner loop is O(n) per i, total O(n²K). With it, O(nK).

---

## 7. Aspects to know

- [x] LIS O(n²) and O(n log n)
- [x] 0/1 knapsack (with reconstruction)
- [x] Unbounded knapsack
- [x] Subset sum / partition equal subset sum
- [x] LCS (with reconstruction)
- [x] Edit distance
- [x] Matrix chain multiplication
- [x] Stock buy/sell (k transactions)
- [x] Min path sum, unique paths in grid
- [x] Word break
- [x] Maximum sum / product subarray (DP form)
- [x] Catalan numbers / counting BSTs

---

**Next:** [problems.md](./problems.md), then [26-dp-on-trees](../26-dp-on-trees/).
