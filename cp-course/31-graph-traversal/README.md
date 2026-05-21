# 31 — Graph Traversal: BFS / DFS

> Goal: traverse, mark, count, find shortest paths in unweighted graphs.

---

## 1. DFS

Standard recursive:
```java
boolean[] vis;
void dfs(int u) {
    vis[u] = true;
    for (int v : adj.get(u)) if (!vis[v]) dfs(v);
}
```

For deep graphs (n ≥ 10⁵), prefer iterative with an explicit stack to avoid `StackOverflowError`:
```java
Deque<Integer> st = new ArrayDeque<>();
st.push(src); vis[src] = true;
while (!st.isEmpty()) {
    int u = st.pop();
    for (int v : adj.get(u)) if (!vis[v]) { vis[v] = true; st.push(v); }
}
```

DFS uses: connected components, cycle detection, topological sort, finding bridges/articulation points (M35), SCC (M36).

---

## 2. BFS — unweighted shortest path

```java
int[] dist = new int[n];
Arrays.fill(dist, -1);
dist[src] = 0;
Deque<Integer> q = new ArrayDeque<>();
q.add(src);
while (!q.isEmpty()) {
    int u = q.poll();
    for (int v : adj.get(u)) if (dist[v] == -1) {
        dist[v] = dist[u] + 1;
        q.add(v);
    }
}
```

`dist[v]` = number of edges in the shortest path from `src` to `v`. O(V + E).

---

## 3. Multi-source BFS

Push *all* sources onto the queue with distance 0. Same loop. Each cell gets its distance to the *nearest* source.

Used for "nearest 0" / "nearest fire" / "nearest gate" grid problems. (See [05-queues-deques](../05-queues-deques/) P3.)

---

## 4. 0-1 BFS

For graphs with edge weights only 0 or 1, use a `Deque`:
- 0-weight edge → `addFirst(v)`.
- 1-weight edge → `addLast(v)`.

```java
Deque<Integer> dq = new ArrayDeque<>();
int[] dist = new int[n];
Arrays.fill(dist, Integer.MAX_VALUE);
dist[src] = 0;
dq.addFirst(src);
while (!dq.isEmpty()) {
    int u = dq.pollFirst();
    for (int[] e : adj.get(u)) {
        int v = e[0], w = e[1];
        if (dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            if (w == 0) dq.addFirst(v);
            else dq.addLast(v);
        }
    }
}
```

O(V + E). A poor man's Dijkstra for restricted weight cases.

---

## 5. Aspects to know

- [x] DFS recursive + iterative
- [x] BFS unweighted SSSP
- [x] Multi-source BFS
- [x] 0-1 BFS
- [x] Connected components, bipartite check (BFS coloring)
- [x] Cycle detection (undirected via DFS, directed via 3-color DFS or topo)
- [x] Flood fill (grid traversal)
- [x] Knight's BFS / chess move BFS

---

**Next:** [problems.md](./problems.md), then [32-shortest-paths](../32-shortest-paths/).
