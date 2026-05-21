# 35 — Cycles, Bridges, Articulation Points

> Goal: find structural features of an undirected graph in O(V + E) via DFS with `low[]` arrays.

---

## 1. Concepts

- **Bridge** — an edge whose removal disconnects the graph.
- **Articulation point** (cut vertex) — a vertex whose removal disconnects the graph.
- **Biconnected component** — maximal subgraph with no articulation points.

These are core for problems about "robust networks", "single point of failure", "what edges/vertices are critical".

---

## 2. Tarjan's algorithm — bridges and articulation points

DFS each vertex. Maintain:
- `disc[u]` — DFS-discovery time of `u`.
- `low[u]` — smallest `disc[v]` reachable from `u`'s subtree by going back along non-tree edges.

For each tree edge `(u, v)`:
- After DFS, `low[u] = min(low[u], low[v])`.
- If `low[v] > disc[u]` → edge `(u, v)` is a **bridge**.
- If `low[v] >= disc[u]` and `u` is not the root → `u` is an **articulation point**. (Root: articulation iff has ≥ 2 children in DFS tree.)

---

## 3. Java implementation

```java
int n, timer;
List<List<int[]>> adj;     // adj.get(u) -> List of {v, edgeId} so we can identify duplicate edges
int[] disc, low;
boolean[] visited;
boolean[] isCut;
List<int[]> bridges;

void dfs(int u, int parentEdge) {
    visited[u] = true;
    disc[u] = low[u] = timer++;
    int children = 0;
    for (int[] e : adj.get(u)) {
        int v = e[0], id = e[1];
        if (id == parentEdge) continue;             // ignore the edge we came in on
        if (visited[v]) {
            low[u] = Math.min(low[u], disc[v]);
        } else {
            dfs(v, id);
            low[u] = Math.min(low[u], low[v]);
            if (low[v] > disc[u]) bridges.add(new int[]{u, v});
            if (low[v] >= disc[u] && parentEdge != -1) isCut[u] = true;
            children++;
        }
    }
    if (parentEdge == -1 && children > 1) isCut[u] = true;
}
```

The trick of passing `parentEdge` (rather than `parent`) handles parallel edges correctly.

---

## 4. Aspects to know

- [x] Bridges (Tarjan)
- [x] Articulation points (Tarjan)
- [x] Biconnected components (extension of bridge/AP algorithm)
- [x] Detect cycle in undirected (DSU or DFS)
- [x] Find a cycle (DFS + parent pointers)
- [x] 2-edge-connectivity, 2-vertex-connectivity

---

**Next:** [problems.md](./problems.md), then [36-strongly-connected](../36-strongly-connected/).
