# 26 — DP on Trees — Problems

---

## P1 — Tree diameter

(See README.)

---

## P2 — Maximum weight independent set on tree

(See README.)

---

## P3 — Sum of distances in a tree (rerooting)

(See README.)

LeetCode 834.

---

## P4 — Height of each subtree

```java
int[] height;
int dfs(int u, int p) {
    int best = 0;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        best = Math.max(best, dfs(v, u) + 1);
    }
    return height[u] = best;
}
```

---

## P5 — Number of nodes at distance K from each node

**Approach.** Combination of subtree-DFS counts and rerooting.

CF 161D — Distance in Tree (specific case for `distance == k`):

```java
// dp[u][i] = # of nodes in subtree of u at distance i from u
// answer = sum over u of pairs where dist(u, v) = k
long ans = 0;
int[][] dp;
void dfs(int u, int p, int k) {
    dp[u][0] = 1;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        dfs(v, u, k);
        // add cross-pairs through u
        for (int i = 0; i < k; i++) ans += (long)dp[u][i] * dp[v][k - 1 - i];
        for (int i = 1; i <= k; i++) dp[u][i] += dp[v][i - 1];
    }
}
// final ans counts each pair twice if endpoints are unordered; divide by 2 if needed
```

---

## P6 — Tree knapsack (subtree value with capacity)

**Problem.** Each node has cost and value. Choose connected subtree containing root with cost ≤ K, max value.

**Approach.** Tree DP with `dp[u][k]` = max value using cost `≤ k` from subtree of `u`. Merge children with knapsack-style combine.

CF 815C, AtCoder Educational DP Contest V (Subtree).

---

## Practice

- CF 1101D — GCD Counting
- CF 161D — Distance in Tree
- CF 219D — Choosing Capital
- CF 581F — Zublicany
- CF 1280C, 1389E (offline-ish)
- AtCoder Educational DP Contest P (Independent Set), V (Subtree)
- LeetCode 834

---

**Next:** [27-dp-bitmask](../27-dp-bitmask/)
