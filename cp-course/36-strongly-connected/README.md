# 36 — Strongly Connected Components

> Goal: decompose a directed graph into SCCs in O(V + E) via Kosaraju's or Tarjan's.

---

## 1. Definition

A **strongly connected component** is a maximal subgraph where every vertex can reach every other.

Decomposing a graph into SCCs gives a **DAG of SCCs** — useful for solving problems on the "condensation" graph.

---

## 2. Kosaraju's algorithm (cleaner to code)

Three steps:
1. DFS the original graph; record vertices in *order of finish* (post-order).
2. Build the **transpose** (reverse all edges).
3. DFS the transpose in reverse finish order. Each DFS tree = one SCC.

```java
int n;
List<List<Integer>> adj, radj;
boolean[] vis;
List<Integer> order;        // finish order
int[] comp;                 // SCC id of each vertex

void dfs1(int u) {
    vis[u] = true;
    for (int v : adj.get(u)) if (!vis[v]) dfs1(v);
    order.add(u);
}
void dfs2(int u, int c) {
    comp[u] = c;
    for (int v : radj.get(u)) if (comp[v] == -1) dfs2(v, c);
}

int kosaraju() {
    vis = new boolean[n];
    order = new ArrayList<>();
    for (int i = 0; i < n; i++) if (!vis[i]) dfs1(i);
    comp = new int[n];
    Arrays.fill(comp, -1);
    int c = 0;
    for (int i = n - 1; i >= 0; i--) {
        int u = order.get(i);
        if (comp[u] == -1) dfs2(u, c++);
    }
    return c;       // number of SCCs
}
```

---

## 3. Tarjan's algorithm (one DFS, slightly trickier)

Maintain `disc[]` and `low[]` like for bridges, plus a stack of in-progress vertices. When `low[u] == disc[u]`, pop until `u` to extract one SCC.

```java
int timer = 0, c = 0;
int[] disc, low, comp;
boolean[] onStack;
Deque<Integer> stack;

void dfs(int u) {
    disc[u] = low[u] = timer++;
    stack.push(u);
    onStack[u] = true;
    for (int v : adj.get(u)) {
        if (disc[v] == -1) { dfs(v); low[u] = Math.min(low[u], low[v]); }
        else if (onStack[v]) low[u] = Math.min(low[u], disc[v]);
    }
    if (low[u] == disc[u]) {
        while (true) {
            int v = stack.pop();
            onStack[v] = false;
            comp[v] = c;
            if (v == u) break;
        }
        c++;
    }
}
```

---

## 4. Condensation graph

After SCC decomposition, build a new graph where each SCC is a vertex; edge `(c1, c2)` exists if any original edge goes from a vertex in `c1` to one in `c2`. Result: a DAG.

Apply DAG DP / topo sort on the condensation for many problems.

---

## 5. Applications

- "Reachability in directed graph" — work on the condensation DAG.
- 2-SAT — convert to implication graph; SAT iff for every variable, x and ¬x are in different SCCs.
- Counting source/sink SCCs.

---

## 6. Aspects to know

- [x] Kosaraju's algorithm
- [x] Tarjan's SCC algorithm
- [x] Condensation graph
- [x] 2-SAT via SCC (recognize)
- [x] When SCC reasoning helps

---

**Next:** [problems.md](./problems.md), then [37-lca-binary-lifting](../37-lca-binary-lifting/).
