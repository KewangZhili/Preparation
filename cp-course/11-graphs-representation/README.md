# 11 — Graphs: Representation

> Goal: read graph input, choose between adjacency list / matrix / edge list, and have templates ready.

---

## 1. Three representations

| Form | Memory | Best for |
|---|---|---|
| **Adjacency list** | O(V + E) | Most graph problems, sparse graphs |
| **Adjacency matrix** | O(V²) | Dense, small V (≤ ~1000), Floyd-Warshall |
| **Edge list** | O(E) | Kruskal's MST, offline processing |

For typical CP graph problems with `V, E ≤ 10^5`, use adjacency list.

---

## 2. Adjacency list

### 2.1 Java

For unweighted graphs:
```java
int n = ni(), m = ni();
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
for (int i = 0; i < m; i++) {
    int u = ni() - 1, v = ni() - 1;       // 1-indexed input → 0-indexed
    adj.get(u).add(v);
    adj.get(v).add(u);                    // remove for directed
}
```

For weighted graphs, store `int[]{to, weight}` or use parallel arrays:
```java
List<int[]> adj = ...;       // adj.get(u) is List<int[]> of {v, w}
adj.get(u).add(new int[]{v, w});
```

For very fast graphs (10⁵+ edges), use **arrays** instead of `ArrayList`:
```java
int[] head = new int[n + 1];
int[] next = new int[2 * m];
int[] to   = new int[2 * m];
int[] wt   = new int[2 * m];
int edges = 0;
Arrays.fill(head, -1);

void addEdge(int u, int v, int w) {
    to[edges] = v; wt[edges] = w;
    next[edges] = head[u];
    head[u] = edges++;
}

// traverse:
for (int e = head[u]; e != -1; e = next[e]) {
    int v = to[e], w = wt[e];
    ...
}
```

This **forward-star** representation is faster and cache-friendlier than `ArrayList`-based.

### 2.2 Rust

Idiomatic:
```rust
let mut adj: Vec<Vec<usize>> = vec![Vec::new(); n];
for _ in 0..m {
    let u: usize = sc.next::<usize>() - 1;
    let v: usize = sc.next::<usize>() - 1;
    adj[u].push(v);
    adj[v].push(u);
}
```

For weighted:
```rust
let mut adj: Vec<Vec<(usize, i64)>> = vec![Vec::new(); n];
adj[u].push((v, w));
```

Forward-star Rust:
```rust
let mut head: Vec<i32> = vec![-1; n];
let mut next: Vec<i32> = vec![-1; 2 * m];
let mut to: Vec<i32> = vec![0; 2 * m];
let mut wt: Vec<i64> = vec![0; 2 * m];
let mut edges = 0usize;

let mut add_edge = |u: usize, v: usize, w: i64,
                    head: &mut [i32], next: &mut [i32], to: &mut [i32], wt: &mut [i64],
                    edges: &mut usize| {
    to[*edges] = v as i32;
    wt[*edges] = w;
    next[*edges] = head[u];
    head[u] = *edges as i32;
    *edges += 1;
};
```

---

## 3. Adjacency matrix

For small dense graphs (V ≤ 500–1000):
```java
long[][] dist = new long[n][n];
for (long[] r : dist) Arrays.fill(r, Long.MAX_VALUE / 4);
for (int i = 0; i < n; i++) dist[i][i] = 0;
for (int i = 0; i < m; i++) {
    int u = ni() - 1, v = ni() - 1, w = ni();
    dist[u][v] = Math.min(dist[u][v], w);
    dist[v][u] = Math.min(dist[v][u], w);
}
```

Used for Floyd-Warshall O(V³).

---

## 4. Edge list

```java
int[][] edges = new int[m][3];      // {u, v, w}
for (int i = 0; i < m; i++) edges[i] = new int[]{ni()-1, ni()-1, ni()};
```

Used for Kruskal's MST (sort by weight) and Bellman-Ford.

---

## 5. Reading conventions on Codeforces

- 1-indexed by default. Subtract 1 to make 0-indexed.
- "Tree" usually = `n` vertices, `n-1` edges, connected, undirected.
- "Connected graph" = single component.
- "Directed graph" — read edges as one-directional only.
- Edges may be duplicated or self-loops — handle if needed.

---

## 6. Aspects to know

- [x] Adjacency list (unweighted, weighted)
- [x] Adjacency matrix (small dense)
- [x] Edge list
- [x] Forward-star (fast adjacency list via arrays)
- [x] 1-indexed → 0-indexed conversion
- [x] Tree as a special graph
- [x] Reading directed vs undirected
- [x] Counting in/out-degrees
- [x] Detecting parallel edges / self-loops

---

**Next:** [problems.md](./problems.md), then [12-dsu](../12-dsu/).
