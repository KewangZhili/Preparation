# 07 — Heaps and Priority Queues

> Goal: O(log n) insert, O(log n) delete-min/max, O(1) peek-min/max. Used in Dijkstra, Prim's MST, top-K, scheduling, median-maintenance.

---

## 1. The interface

A **(binary) heap** is a complete binary tree (typically array-backed) with the heap property: parent ≤ children (min-heap) or parent ≥ children (max-heap).

| Op | Time |
|---|---|
| Push | O(log n) |
| Pop (min/max) | O(log n) |
| Peek | O(1) |
| Build from n elements | O(n) — heapify |

In CP, the standard library types you use:
- Java: `PriorityQueue<T>` — min-heap by default.
- Rust: `BinaryHeap<T>` — **max-heap** by default; use `Reverse` for min.

---

## 2. Java `PriorityQueue`

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();      // min-heap
pq.add(3); pq.add(1); pq.add(2);
pq.peek();          // 1
pq.poll();          // 1
pq.size();
```

Max-heap:
```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Comparator.reverseOrder());
```

Custom comparator (sort by struct field):
```java
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
```

For dijkstra-style `(distance, node)` pairs, use `int[]{dist, node}` or `long[]` with `Long.compare`. Boxing-free.

Build from collection in O(n):
```java
PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(3, 1, 4, 1, 5));
```

---

## 3. Rust `BinaryHeap`

```rust
use std::collections::BinaryHeap;

let mut h: BinaryHeap<i64> = BinaryHeap::new();    // max-heap
h.push(3); h.push(1); h.push(2);
h.peek();           // Some(&3)
h.pop();             // Some(3)
```

Min-heap:
```rust
use std::cmp::Reverse;
let mut h: BinaryHeap<Reverse<i64>> = BinaryHeap::new();
h.push(Reverse(3));
let smallest = h.pop().unwrap().0;
```

Custom orderings: implement `Ord` on your type, or use `Reverse` / a wrapper.

---

## 4. Common patterns

### 4.1 Top-K by frequency / value

Maintain a heap of size `k`. Push each new item; if size exceeds `k`, pop. O(n log k).

For top-K *largest*, use a min-heap of size k (so the smallest of the top-K is on top, easy to evict).
For top-K *smallest*, use a max-heap of size k.

### 4.2 Merge K sorted streams

Min-heap of (value, stream-id). Pop min, advance that stream, push its next value. Time O(N log K).

### 4.3 Dijkstra's algorithm

Min-heap of `(distance, node)`. Pop, relax outgoing edges. O((V + E) log V). Module [32](../32-shortest-paths/).

### 4.4 Prim's MST

Min-heap of `(weight, node)`. Pop, add to MST, push outgoing edges of newly added node. Module [33](../33-mst/).

### 4.5 Median maintenance (running median)

Two heaps:
- `low` — max-heap of the smaller half.
- `high` — min-heap of the larger half.

Invariants: `|low| == |high|` or `|low| == |high| + 1`. Median = `low.peek()` when sizes equal-ish.

Insert each element into one heap (whichever invariant requires), then rebalance.

```java
class MedianFinder {
    PriorityQueue<Integer> lo = new PriorityQueue<>(Comparator.reverseOrder());
    PriorityQueue<Integer> hi = new PriorityQueue<>();
    public void add(int x) {
        lo.add(x);
        hi.add(lo.poll());
        if (hi.size() > lo.size()) lo.add(hi.poll());
    }
    public double median() {
        return lo.size() > hi.size() ? lo.peek() : (lo.peek() + hi.peek()) / 2.0;
    }
}
```

---

## 5. Indexed priority queue / decrease-key

`PriorityQueue` doesn't support `decrease-key`. Standard CP workaround: **lazy deletion** — push the new value; when popping, skip stale entries. Common in Dijkstra:

```java
while (!pq.isEmpty()) {
    int[] cur = pq.poll();
    int u = cur[1]; long d = cur[0];
    if (d > dist[u]) continue;        // stale, skip
    for (...) {
        if (newDist < dist[v]) {
            dist[v] = newDist;
            pq.add(new int[]{ ... new dist ... , v});
        }
    }
}
```

This is the standard "Dijkstra with lazy deletion" pattern. Adds O(log n) per push, but no real-decrease-key needed.

---

## 6. Aspects to know

- [x] Push, pop, peek
- [x] Min-heap vs max-heap (and the `Reverse` trick in Rust)
- [x] Heapify O(n) construction
- [x] Top-K largest / smallest
- [x] Merge K sorted lists / streams
- [x] Dijkstra
- [x] Prim
- [x] K closest points
- [x] Median maintenance with two heaps
- [x] K-th smallest in matrix / multiset
- [x] Lazy deletion / decrease-key emulation

---

**Next:** [problems.md](./problems.md), then [08-trees-binary](../08-trees-binary/).
