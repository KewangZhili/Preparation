# 37 — LCA via Binary Lifting

> Goal: O(log n) per LCA query after O(n log n) preprocessing on a tree.

---

## 1. Binary lifting

For each node `u`, precompute `up[u][k]` = the 2^k-th ancestor of `u`.

Recurrence: `up[u][k] = up[ up[u][k-1] ][k-1]`.

After this table is built, you can:
- Jump `u` up by exactly `d` levels in O(log d): for each bit of `d`, jump that many.
- Find LCA(u, v) in O(log n): bring deeper one to same depth; then lift both in lockstep using powers of 2 from high to low.

---

## 2. Java implementation

```java
int n, LOG;
int[][] up;
int[] depth;
List<List<Integer>> adj;

void preprocess(int root) {
    LOG = (int) Math.ceil(Math.log(n) / Math.log(2)) + 1;
    up = new int[LOG][n];
    depth = new int[n];
    Arrays.fill(up[0], -1);
    dfs(root, -1, 0);
    for (int k = 1; k < LOG; k++)
        for (int u = 0; u < n; u++)
            up[k][u] = (up[k-1][u] == -1) ? -1 : up[k-1][up[k-1][u]];
}
void dfs(int u, int p, int d) {
    depth[u] = d;
    up[0][u] = p;
    for (int v : adj.get(u)) if (v != p) dfs(v, u, d + 1);
}

int kthAncestor(int u, int k) {
    for (int i = 0; i < LOG; i++)
        if (((k >> i) & 1) == 1) {
            u = up[i][u];
            if (u == -1) return -1;
        }
    return u;
}

int lca(int u, int v) {
    if (depth[u] < depth[v]) { int t = u; u = v; v = t; }
    u = kthAncestor(u, depth[u] - depth[v]);
    if (u == v) return u;
    for (int k = LOG - 1; k >= 0; k--) {
        if (up[k][u] != up[k][v]) {
            u = up[k][u];
            v = up[k][v];
        }
    }
    return up[0][u];
}
```

DFS may need iterative form for large `n` (>10⁵).

---

## 3. Distance between two nodes

`dist(u, v) = depth[u] + depth[v] - 2 * depth[lca(u, v)]`.

---

## 4. Path queries on a tree

For "max edge weight on path from u to v" or similar associative-but-not-invertible operations, store the aggregate along with `up[]`:

```java
long[][] maxEdge;       // maxEdge[k][u] = max edge weight in 2^k jump from u
```

Same recurrence: combine over the two halves of the jump.

For invertible operations (sum), use Euler tour + Fenwick or HLD; binary lifting can also work but is heavier.

---

## 5. Aspects to know

- [x] Binary lifting table construction
- [x] K-th ancestor in O(log k)
- [x] LCA in O(log n)
- [x] Distance between two nodes
- [x] Aggregates along the path (max, gcd) via lifting
- [x] Alternative: Euler tour + RMQ for O(1) LCA after O(n log n) prep

---

**Next:** [problems.md](./problems.md), then [38-number-theory](../38-number-theory/).
