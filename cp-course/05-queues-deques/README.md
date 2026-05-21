# 05 — Queues, Deques, Monotonic Deques

> Goal: BFS uses queues. Sliding-window-max uses monotonic deques. Both are everywhere.

---

## 1. Queue (FIFO)

| | Java | Rust |
|---|---|---|
| Type | `ArrayDeque<T>` (used as queue) | `VecDeque<T>` |
| Enqueue | `q.add(x)` / `q.offer(x)` | `q.push_back(x)` |
| Dequeue | `q.poll()` | `q.pop_front()` |
| Peek | `q.peek()` | `q.front()` |

**Don't use `LinkedList`** — `ArrayDeque` is faster.

Classic uses:
- BFS in graphs / trees.
- Producer / consumer patterns.

---

## 2. Deque (double-ended)

Same `ArrayDeque` (Java) / `VecDeque` (Rust). Operations on both ends in O(1):

```java
q.addFirst(x); q.addLast(x);
q.pollFirst();  q.pollLast();
q.peekFirst(); q.peekLast();
```

```rust
q.push_front(x); q.push_back(x);
q.pop_front();   q.pop_back();
q.front();       q.back();
```

---

## 3. Monotonic deque — sliding window minimum/maximum

The most useful deque pattern in CP.

**Problem.** Given array `a[0..n)` and window size `k`, output the minimum of every window `a[i..i+k]` for `i = 0..n-k`.

**Approach.** Maintain a deque of *indices* such that the values they point to are monotonically increasing front-to-back. The front is always the index of the current window's minimum.

When advancing the window:
1. Pop from the **back** while the back's value `>=` the new element's value (it can never be the min while the new one is around).
2. Push the new index to the back.
3. Pop from the **front** if it's outside the window.
4. The front is the answer for the current window.

O(n) — each index pushed and popped at most once.

**Java:**
```java
static int[] slidingMin(int[] a, int k) {
    int n = a.length;
    int[] out = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && a[dq.peekLast()] >= a[i]) dq.pollLast();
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

fn sliding_min(a: &[i64], k: usize) -> Vec<i64> {
    let n = a.len();
    let mut out = Vec::with_capacity(n - k + 1);
    let mut dq: VecDeque<usize> = VecDeque::new();
    for i in 0..n {
        while let Some(&back) = dq.back() {
            if a[back] >= a[i] { dq.pop_back(); } else { break; }
        }
        dq.push_back(i);
        if let Some(&front) = dq.front() {
            if front + k <= i { dq.pop_front(); }
        }
        if i + 1 >= k { out.push(a[*dq.front().unwrap()]); }
    }
    out
}
```

For sliding max: flip the comparison (`<=` instead of `>=`).

---

## 4. 0-1 BFS — special use of deque

For graphs with edge weights 0 or 1 only, use a deque instead of a priority queue:
- Push 0-weight edges to the **front**; 1-weight edges to the **back**.
- Same single-source-shortest-path output as Dijkstra, in O(V + E).

Covered in [31-graph-traversal](../31-graph-traversal/).

---

## 5. BFS using a queue

```java
static int[] bfs(int n, List<List<Integer>> adj, int src) {
    int[] dist = new int[n];
    Arrays.fill(dist, -1);
    dist[src] = 0;
    Deque<Integer> q = new ArrayDeque<>();
    q.add(src);
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int v : adj.get(u)) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.add(v);
            }
        }
    }
    return dist;
}
```

```rust
use std::collections::VecDeque;

fn bfs(n: usize, adj: &[Vec<usize>], src: usize) -> Vec<i64> {
    let mut dist = vec![-1i64; n];
    dist[src] = 0;
    let mut q: VecDeque<usize> = VecDeque::new();
    q.push_back(src);
    while let Some(u) = q.pop_front() {
        for &v in &adj[u] {
            if dist[v] == -1 {
                dist[v] = dist[u] + 1;
                q.push_back(v);
            }
        }
    }
    dist
}
```

---

## 6. Aspects to know

- [x] Plain queue, deque
- [x] BFS via queue
- [x] Multi-source BFS via queue (push all sources at start)
- [x] Sliding window min/max via monotonic deque
- [x] 0-1 BFS via deque
- [x] Topological sort via Kahn's algorithm (queue of zero-indegree)
- [x] Graph traversal in level order

---

**Next:** [problems.md](./problems.md), then [06-hash-maps-sets](../06-hash-maps-sets/).
