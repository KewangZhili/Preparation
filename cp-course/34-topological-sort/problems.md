# 34 — Topological Sort — Problems

---

## P1 — Course schedule (cycle / order)

(See README.)

LeetCode 207, 210.

---

## P2 — Number of paths in a DAG (modular)

```java
long countPaths(int n, List<List<Integer>> adj, int s, int t, long mod) {
    int[] order = topoSort(n, adj);
    long[] dp = new long[n];
    dp[s] = 1;
    for (int u : order) {
        for (int v : adj.get(u)) dp[v] = (dp[v] + dp[u]) % mod;
    }
    return dp[t];
}
```

---

## P3 — Longest path in DAG

(See README.)

---

## P4 — Smallest lexicographic topological order

Use a min-heap instead of a queue in Kahn's:
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
```

When ties in indegree-zero, smallest first.

---

## Practice

- LeetCode 207, 210, 269 (alien dictionary), 444, 802 (eventual safe states)
- CF 510C — Fox And Names
- CF 1385E — Directing Edges
- AtCoder ABC 223D — Restricted Permutation

---

**Next:** [35-cycles-bridges-articulation](../35-cycles-bridges-articulation/)
