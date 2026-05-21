# 34 — Topological Sort + DAG DP

> Goal: linear ordering of a DAG; once ordered, DP on a DAG is just iteration in topo order.

---

## 1. Topological sort

Two methods:

### 1.1 Kahn's algorithm (BFS-based)

Compute indegrees. Push zero-indegree nodes to a queue. Pop, output, decrement neighbors' indegree; push when zero.

```java
int[] topoSort(int n, List<List<Integer>> adj) {
    int[] in = new int[n];
    for (int u = 0; u < n; u++) for (int v : adj.get(u)) in[v]++;
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (in[i] == 0) q.add(i);
    int[] out = new int[n]; int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        out[idx++] = u;
        for (int v : adj.get(u)) if (--in[v] == 0) q.add(v);
    }
    if (idx != n) return null;       // cycle
    return out;
}
```

### 1.2 DFS-based topo sort

Run DFS; output each node *after* all its descendants → reverse the order.

```java
boolean[] vis;
List<Integer> order;
void dfs(int u, List<List<Integer>> adj) {
    vis[u] = true;
    for (int v : adj.get(u)) if (!vis[v]) dfs(v, adj);
    order.add(u);
}
int[] topoDFS(int n, List<List<Integer>> adj) {
    vis = new boolean[n];
    order = new ArrayList<>();
    for (int i = 0; i < n; i++) if (!vis[i]) dfs(i, adj);
    Collections.reverse(order);
    int[] out = new int[n];
    for (int i = 0; i < n; i++) out[i] = order.get(i);
    return out;
}
```

(Doesn't detect cycles directly; combine with cycle detection.)

---

## 2. DAG DP

Once topo-sorted, iterate vertices in order; each one's DP only depends on already-processed nodes.

Example — count number of paths from `s` to `t` in a DAG:
```java
long[] paths = new long[n];
paths[s] = 1;
for (int u : topoOrder) {
    for (int v : adj.get(u)) paths[v] += paths[u];
}
return paths[t];
```

Example — longest path in a DAG:
```java
long[] dp = new long[n];
for (int u : topoOrder)
    for (int[] e : adj.get(u)) {
        int v = e[0]; long w = e[1];
        if (dp[u] + w > dp[v]) dp[v] = dp[u] + w;
    }
return Arrays.stream(dp).max().getAsLong();
```

---

## 3. Course schedule

Classic application: given `numCourses` and prerequisites `(a, b)` ("a depends on b"), output a valid order or detect impossibility.

LeetCode 207, 210.

---

## 4. Aspects to know

- [x] Kahn's algorithm
- [x] DFS-based topo sort
- [x] Cycle detection in directed graph
- [x] DAG longest/shortest path / number of paths
- [x] DAG DP for "if I do X, what's the max value reachable?"
- [x] Building dependency order

---

**Next:** [problems.md](./problems.md), then [35-cycles-bridges-articulation](../35-cycles-bridges-articulation/).
