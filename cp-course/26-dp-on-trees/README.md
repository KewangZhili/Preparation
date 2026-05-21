# 26 — DP on Trees

> Goal: solve "for each subtree, compute X" problems in O(n) via post-order DFS, and "for each rooted choice, compute X" via rerooting.

---

## 1. The basic pattern

For tree DP rooted at vertex 0:
- DFS from root.
- For each child, recursively compute `dp[child]`.
- Combine children's DPs into `dp[u]`.

```java
List<List<Integer>> adj;
long[] dp;
void dfs(int u, int p) {
    dp[u] = base_case;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        dfs(v, u);
        dp[u] = combine(dp[u], dp[v]);
    }
}
```

---

## 2. Standard examples

### 2.1 Subtree size

```java
int[] sz;
void dfs(int u, int p) {
    sz[u] = 1;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        dfs(v, u);
        sz[u] += sz[v];
    }
}
```

### 2.2 Diameter of a tree (two DFS or one DFS)

**One-DFS approach.** For each node, the longest path through it is the sum of the two largest "depth from this node" values among children.

```java
int diameter = 0;
int dfsDepth(int u, int p) {
    int best1 = 0, best2 = 0;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        int d = dfsDepth(v, u) + 1;
        if (d > best1) { best2 = best1; best1 = d; }
        else if (d > best2) best2 = d;
    }
    diameter = Math.max(diameter, best1 + best2);
    return best1;
}
```

### 2.3 Maximum independent set on a tree

**Problem.** Pick a subset of vertices with no two adjacent. Maximize total weight.

State: for each `u`, two values:
- `dp[u][0]` = max weight in subtree of `u` if `u` is NOT picked.
- `dp[u][1]` = max weight in subtree of `u` if `u` IS picked.

```java
long[][] dp;
void dfs(int u, int p) {
    dp[u][1] = w[u];
    dp[u][0] = 0;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        dfs(v, u);
        dp[u][0] += Math.max(dp[v][0], dp[v][1]);
        dp[u][1] += dp[v][0];        // u picked → v not picked
    }
}
// answer = max(dp[root][0], dp[root][1])
```

### 2.4 Distance from each node to all others (rerooting)

**Problem.** For each node `u`, compute `sum_v dist(u, v)`.

**Approach.** Compute it for the root in O(n) with one DFS. Then for each other node, derive its sum from its parent's sum in O(1) — this is **rerooting**.

```java
long[] subSum;     // sum of distances from u to all nodes in u's subtree
int[]  sz;
long[] ans;        // answer for each node

void dfs1(int u, int p) {
    sz[u] = 1; subSum[u] = 0;
    for (int v : adj.get(u)) {
        if (v == p) continue;
        dfs1(v, u);
        sz[u] += sz[v];
        subSum[u] += subSum[v] + sz[v];
    }
}
void dfs2(int u, int p) {
    for (int v : adj.get(u)) {
        if (v == p) continue;
        // re-rooting: shifting from u to v
        ans[v] = ans[u] - sz[v] + (n - sz[v]);
        dfs2(v, u);
    }
}
// init: ans[root] = subSum[root]; then dfs2(root, -1).
```

This is the **rerooting technique** — compute the answer for one root, then propagate adjustments to the rest. O(n).

---

## 3. The recipe for tree DP

1. Define the state per node (often two or more values).
2. The transition is "combine the states of all children".
3. DFS post-order from root.
4. If you need the answer "rooted at every node", consider rerooting.

---

## 4. Aspects to know

- [x] Subtree size
- [x] Tree diameter (one or two DFS)
- [x] Tree DP with two states (taken / not taken)
- [x] Tree DP with multiple children combined
- [x] Tree DP with knapsack-style merge per node
- [x] Rerooting technique
- [x] Heavy path decomposition (advanced; rare ≤ 1800)
- [x] Centroid decomposition (advanced)

---

**Next:** [problems.md](./problems.md), then [27-dp-bitmask](../27-dp-bitmask/).
