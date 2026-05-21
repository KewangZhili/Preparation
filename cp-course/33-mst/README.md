# 33 — Minimum Spanning Trees

> Goal: Kruskal's via DSU; Prim's via heap. Both compute MST on a connected weighted undirected graph in O(E log V).

---

## 1. Kruskal's algorithm (DSU)

Sort edges by weight; pick the smallest edge that doesn't form a cycle (using DSU); stop when V-1 edges picked.

```java
class Edge { int u, v, w; Edge(int u, int v, int w) { this.u = u; this.v = v; this.w = w; } }

long kruskal(int n, List<Edge> edges) {
    edges.sort((a, b) -> Integer.compare(a.w, b.w));
    DSU dsu = new DSU(n);
    long total = 0;
    int picked = 0;
    for (Edge e : edges) {
        if (dsu.union(e.u, e.v)) {
            total += e.w;
            if (++picked == n - 1) break;
        }
    }
    return total;
}
```

O(E log E) sort + nearly O(E) DSU.

---

## 2. Prim's algorithm (heap)

Grow the MST one vertex at a time. Use a min-heap of edges adjacent to the current tree.

```java
long prim(int n, List<List<long[]>> adj) {        // adj: {v, w}
    boolean[] inMst = new boolean[n];
    PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[1], b[1]));   // {node, weight}
    pq.add(new long[]{0, 0});
    long total = 0;
    int picked = 0;
    while (!pq.isEmpty() && picked < n) {
        long[] cur = pq.poll();
        int u = (int) cur[0]; long w = cur[1];
        if (inMst[u]) continue;
        inMst[u] = true;
        total += w;
        picked++;
        for (long[] e : adj.get(u)) if (!inMst[(int)e[0]]) pq.add(new long[]{e[0], e[1]});
    }
    return total;
}
```

O((V + E) log V).

---

## 3. Which to use

- **Kruskal**: edges already given as a list. Cleaner with DSU. Same complexity.
- **Prim**: when graph is in adjacency-list form and you want online growth.

In CP, **Kruskal** is more common (sort + DSU is short, fast, robust).

---

## 4. Variants

### 4.1 MST with constraints

For "minimum-bottleneck spanning tree" (minimize max edge weight in tree), the MST itself solves it — every tree edge in the MST is the min-bottleneck on its path.

### 4.2 Minimum spanning forest

If graph isn't connected, run Kruskal — you get an MST per component.

### 4.3 Maximum spanning tree

Sort descending; same algorithm.

### 4.4 Online MST / Dynamic connectivity

For online edge insertions, link-cut trees or offline DSU rollback. Heavyweight.

---

## 5. Aspects to know

- [x] Kruskal via DSU
- [x] Prim via heap
- [x] Both work on connected graph
- [x] Spanning forest for disconnected
- [x] Min-bottleneck path (MST property)
- [x] Maximum spanning tree
- [x] Borůvka's algorithm (recognize)

---

**Next:** [problems.md](./problems.md), then [34-topological-sort](../34-topological-sort/).
