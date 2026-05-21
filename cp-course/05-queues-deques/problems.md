# 05 — Queues, Deques — Problems

---

## P1 — Sliding window maximum

(Sliding window minimum is in README; max flips comparison.)

**Java:**
```java
static int[] slidingMax(int[] a, int k) {
    int n = a.length;
    int[] out = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast();
        dq.addLast(i);
        if (dq.peekFirst() <= i - k) dq.pollFirst();
        if (i >= k - 1) out[i - k + 1] = a[dq.peekFirst()];
    }
    return out;
}
```

**Rust:**
```rust
use std::collections::VecDeque;

fn sliding_max(a: &[i64], k: usize) -> Vec<i64> {
    let n = a.len();
    let mut out = Vec::with_capacity(n - k + 1);
    let mut dq: VecDeque<usize> = VecDeque::new();
    for i in 0..n {
        while let Some(&b) = dq.back() { if a[b] <= a[i] { dq.pop_back(); } else { break; } }
        dq.push_back(i);
        if let Some(&f) = dq.front() { if f + k <= i { dq.pop_front(); } }
        if i + 1 >= k { out.push(a[*dq.front().unwrap()]); }
    }
    out
}
```

---

## P2 — BFS shortest path on unweighted graph

See README BFS skeleton. Returns `dist[v]` = shortest path length from `src` in edges.

---

## P3 — Multi-source BFS (e.g., distance to nearest 0 in grid)

**Problem.** Grid; each cell is 0 or 1. For each 1, find distance to nearest 0.

**Approach.** Push *all* zero cells onto the queue at the start with distance 0. Run BFS. O(R*C).

**Java:**
```java
static int[][] nearestZero(int[][] m) {
    int R = m.length, C = m[0].length;
    int[][] dist = new int[R][C];
    for (int[] row : dist) Arrays.fill(row, -1);
    Deque<int[]> q = new ArrayDeque<>();
    for (int r = 0; r < R; r++)
        for (int c = 0; c < C; c++)
            if (m[r][c] == 0) { dist[r][c] = 0; q.add(new int[]{r, c}); }
    int[] dx = {1, -1, 0, 0}, dy = {0, 0, 1, -1};
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        for (int d = 0; d < 4; d++) {
            int nr = cur[0] + dx[d], nc = cur[1] + dy[d];
            if (nr < 0 || nr >= R || nc < 0 || nc >= C) continue;
            if (dist[nr][nc] != -1) continue;
            dist[nr][nc] = dist[cur[0]][cur[1]] + 1;
            q.add(new int[]{nr, nc});
        }
    }
    return dist;
}
```

---

## P4 — Sliding window with at most K distinct elements (longest)

**Problem.** Longest subarray with at most `k` distinct values.

**Approach.** Sliding window. Maintain `HashMap` of counts. When distinct count exceeds `k`, shrink from left.

**Java:**
```java
static int longestK(int[] a, int k) {
    HashMap<Integer, Integer> cnt = new HashMap<>();
    int best = 0, l = 0;
    for (int r = 0; r < a.length; r++) {
        cnt.merge(a[r], 1, Integer::sum);
        while (cnt.size() > k) {
            cnt.merge(a[l], -1, Integer::sum);
            if (cnt.get(a[l]) == 0) cnt.remove(a[l]);
            l++;
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

(Rust analog mechanical with `HashMap<i64, i64>`.)

---

## P5 — Topological sort (Kahn / BFS)

**Problem.** Given DAG, return any valid topological order.

**Approach.** Compute indegree of each node. Push all zero-indegree nodes onto a queue. Pop, output, decrement indegree of neighbors; if any becomes zero, push it.

**Java:**
```java
static int[] topoSort(int n, List<List<Integer>> adj) {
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
    if (idx != n) return null;        // cycle
    return out;
}
```

(More on topo sort and DAG DP in [34-topological-sort](../34-topological-sort/).)

---

## Practice

- LeetCode 239 (sliding window max), 1438 (longest subarray with abs diff ≤ limit — uses sliding window min and max simultaneously)
- CF 1077C (sliding-window-min variant)
- CF 1077D — Cutting Out
- CF 1029C — Maximal Intersection
- CF 1234D — Distinct Characters Queries (queue-ish + segtree)
- CF 1118E — Bracket Sequences Concatenation Problem (queue/stack)

---

**Next:** [06-hash-maps-sets](../06-hash-maps-sets/)
