# 32 — Shortest Paths — Problems

---

## P1 — Dijkstra single-source

(See README.)

---

## P2 — Network delay time (Dijkstra)

LeetCode 743. Find max time for signal to reach all nodes from a single source. Apply Dijkstra; max of `dist[]`.

---

## P3 — Cheapest flights within K stops (modified Dijkstra / BFS)

**Problem.** Min-cost path with at most K intermediate stops.

**Approach.** Modified Dijkstra where state is `(city, stopsUsed)`. Or Bellman-Ford for K+1 iterations.

```java
int findCheapest(int n, int[][] flights, int src, int dst, int k) {
    int INF = Integer.MAX_VALUE / 2;
    int[] dist = new int[n];
    Arrays.fill(dist, INF);
    dist[src] = 0;
    for (int i = 0; i <= k; i++) {
        int[] tmp = dist.clone();
        for (int[] f : flights) {
            if (dist[f[0]] + f[2] < tmp[f[1]]) tmp[f[1]] = dist[f[0]] + f[2];
        }
        dist = tmp;
    }
    return dist[dst] >= INF ? -1 : dist[dst];
}
```

LeetCode 787.

---

## P4 — Floyd-Warshall on a small graph

(See README.) For "min-cost between all pairs", "transitive closure", etc.

---

## P5 — Negative cycle detection

(See README's Bellman-Ford with extra V-th pass.)

---

## Practice

- LeetCode 743, 787, 1631, 1334, 882
- CF 20C — Dijkstra? (the canonical problem)
- CF 295B — Greg and Graph (Floyd-Warshall in reverse)
- CF 449B — Jzzhu and Cities (Dijkstra with extra constraints)
- CF 1487F (Dijkstra) — Ones (deeper version)
- CF Edu — "Dijkstra's algorithm" course

---

**Next:** [33-mst](../33-mst/)
