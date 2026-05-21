# 31 — Graph Traversal — Problems

---

## P1 — Number of islands (flood fill)

**Problem.** Grid of '0' and '1'. Count connected components of '1's.

```java
int numIslands(char[][] g) {
    int R = g.length, C = g[0].length;
    int count = 0;
    for (int r = 0; r < R; r++)
        for (int c = 0; c < C; c++)
            if (g[r][c] == '1') {
                count++;
                fill(g, r, c);
            }
    return count;
}
void fill(char[][] g, int r, int c) {
    if (r < 0 || r >= g.length || c < 0 || c >= g[0].length || g[r][c] != '1') return;
    g[r][c] = '0';
    fill(g, r+1, c); fill(g, r-1, c); fill(g, r, c+1); fill(g, r, c-1);
}
```

LeetCode 200.

---

## P2 — Bipartite check (BFS coloring)

```java
boolean isBipartite(int n, List<List<Integer>> adj) {
    int[] color = new int[n];
    Arrays.fill(color, -1);
    for (int s = 0; s < n; s++) {
        if (color[s] != -1) continue;
        color[s] = 0;
        Deque<Integer> q = new ArrayDeque<>();
        q.add(s);
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : adj.get(u)) {
                if (color[v] == -1) { color[v] = 1 - color[u]; q.add(v); }
                else if (color[v] == color[u]) return false;
            }
        }
    }
    return true;
}
```

---

## P3 — Detect cycle in directed graph (3-color DFS)

```java
int[] state;       // 0 = white, 1 = gray, 2 = black
boolean dfs(int u, List<List<Integer>> adj) {
    state[u] = 1;
    for (int v : adj.get(u)) {
        if (state[v] == 1) return true;          // back edge
        if (state[v] == 0 && dfs(v, adj)) return true;
    }
    state[u] = 2;
    return false;
}
boolean hasCycle(int n, List<List<Integer>> adj) {
    state = new int[n];
    for (int i = 0; i < n; i++) if (state[i] == 0 && dfs(i, adj)) return true;
    return false;
}
```

---

## P4 — Word Ladder (BFS)

**Problem.** Begin → end words via 1-letter changes; intermediate words must be in dict. Min steps.

(Standard BFS on implicit graph.) LeetCode 127.

---

## P5 — Shortest path in binary matrix

(Multi-source / single-source BFS.) LeetCode 1091.

---

## Practice

- LeetCode 200, 547, 695, 994, 200, 127, 1091, 994 (rotting oranges), 286 (walls/gates)
- CF 580C — Kefa and Park (DFS on tree)
- CF 977E — Cyclic Components (DFS)
- CF 1265D — Beautiful Bracket Sequence (BFS-ish)
- CF 1167C — News Distribution

---

**Next:** [32-shortest-paths](../32-shortest-paths/)
