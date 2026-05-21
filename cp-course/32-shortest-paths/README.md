# 32 — Shortest Paths

> Goal: Dijkstra (positive edges), Bellman-Ford (negatives + cycle detection), Floyd-Warshall (all-pairs, dense).

---

## 1. Decision tree

| Constraint | Algorithm | Time |
|---|---|---|
| Unweighted | BFS | O(V + E) |
| Weights 0/1 | 0-1 BFS | O(V + E) |
| Non-negative weights | Dijkstra | O((V + E) log V) |
| Possibly negative weights, no negative cycle | Bellman-Ford | O(V·E) |
| All-pairs, dense, V ≤ 500 | Floyd-Warshall | O(V³) |
| All-pairs sparse | V × Dijkstra | O(V (V + E) log V) |

---

## 2. Dijkstra (with `long` distances and lazy deletion)

```java
import java.util.*;

long[] dijkstra(int n, List<List<long[]>> adj, int src) {       // adj.get(u) -> List of {v, w}
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
    pq.add(new long[]{0, src});
    while (!pq.isEmpty()) {
        long[] cur = pq.poll();
        long d = cur[0]; int u = (int) cur[1];
        if (d > dist[u]) continue;          // lazy deletion
        for (long[] e : adj.get(u)) {
            int v = (int) e[0]; long w = e[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.add(new long[]{dist[v], v});
            }
        }
    }
    return dist;
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn dijkstra(n: usize, adj: &[Vec<(usize, i64)>], src: usize) -> Vec<i64> {
    let mut dist = vec![i64::MAX; n];
    dist[src] = 0;
    let mut pq: BinaryHeap<Reverse<(i64, usize)>> = BinaryHeap::new();
    pq.push(Reverse((0, src)));
    while let Some(Reverse((d, u))) = pq.pop() {
        if d > dist[u] { continue; }
        for &(v, w) in &adj[u] {
            let nd = dist[u] + w;
            if nd < dist[v] {
                dist[v] = nd;
                pq.push(Reverse((nd, v)));
            }
        }
    }
    dist
}
```

The lazy-deletion idiom (`if d > dist[u] continue;`) is what makes the textbook Dijkstra-with-decrease-key unnecessary. Heap may contain stale entries; we just skip them.

**Don't use Dijkstra with negative edges.** It's incorrect.

---

## 3. Bellman-Ford

For graphs with possibly negative edges. O(V · E).

```java
long[] bellmanFord(int n, int[][] edges, int src) {     // edges: {u, v, w}
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE / 4);
    dist[src] = 0;
    for (int i = 0; i < n - 1; i++) {
        for (int[] e : edges) {
            if (dist[e[0]] + e[2] < dist[e[1]]) dist[e[1]] = dist[e[0]] + e[2];
        }
    }
    // negative cycle detection
    for (int[] e : edges) {
        if (dist[e[0]] + e[2] < dist[e[1]]) {
            // negative cycle reachable from src; mark or throw
        }
    }
    return dist;
}
```

V-1 relaxation passes. If we can relax further on the V-th pass, there's a negative cycle.

---

## 4. Floyd-Warshall

All-pairs shortest paths. O(V³). For V ≤ 500.

```java
long[][] dist = new long[n][n];
for (long[] r : dist) Arrays.fill(r, Long.MAX_VALUE / 4);
for (int i = 0; i < n; i++) dist[i][i] = 0;
for (int[] e : edges) dist[e[0]][e[1]] = Math.min(dist[e[0]][e[1]], e[2]);

for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (dist[i][k] + dist[k][j] < dist[i][j])
                dist[i][j] = dist[i][k] + dist[k][j];
```

The `k` loop **must be outermost**. The DP relaxes paths that go through nodes `0..=k` only.

---

## 5. SPFA — Bellman-Ford with queue (often faster)

A queue-based variant of Bellman-Ford that's often much faster in practice (though same worst-case complexity).

Mostly used in problem-set solutions. Has adversarial worst cases (Codeforces sometimes targets SPFA).

---

## 6. Reconstructing the path

Maintain `parent[v]` updated during relaxation. After Dijkstra/etc., walk back from target.

```java
int[] parent = new int[n];
Arrays.fill(parent, -1);
// ... in relaxation:
parent[v] = u;

// reconstruction:
List<Integer> path = new ArrayList<>();
for (int x = target; x != -1; x = parent[x]) path.add(x);
Collections.reverse(path);
```

---

## 7. Aspects to know

- [x] Dijkstra with lazy deletion
- [x] Bellman-Ford + negative cycle detection
- [x] Floyd-Warshall (and the subtle outer-k loop)
- [x] 0-1 BFS for {0, 1} weights
- [x] BFS for unweighted
- [x] Path reconstruction via parent[]
- [x] K-shortest paths (Yen's) — recognize
- [x] Johnson's algorithm for sparse APSP (recognize)

---

**Next:** [problems.md](./problems.md), then [33-mst](../33-mst/).
