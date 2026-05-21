# 03 — Linked Lists — Problems

These are mostly *interview classics*. They test technique. CF rarely poses problems in linked-list form directly — you'll usually see the patterns ported into array-shaped problems.

---

## P1 — Reverse linked list

Already shown in the README. Java + Rust (using the index-based form):

**Rust (index-based):**
```rust
fn reverse_idx(next: &mut [i32], head: i32) -> i32 {
    let mut prev = -1i32;
    let mut cur = head;
    while cur != -1 {
        let nxt = next[cur as usize];
        next[cur as usize] = prev;
        prev = cur;
        cur = nxt;
    }
    prev
}
```

---

## P2 — Reverse in groups of k

**Approach.** Reverse first k, recurse / iterate for the rest.

**Java:**
```java
static Node reverseK(Node head, int k) {
    // count first; if fewer than k remain, return as-is
    Node t = head;
    int n = 0;
    while (t != null && n < k) { t = t.next; n++; }
    if (n < k) return head;

    Node prev = reverseK(t, k);
    Node cur = head;
    for (int i = 0; i < k; i++) {
        Node nxt = cur.next;
        cur.next = prev;
        prev = cur;
        cur = nxt;
    }
    return prev;
}
```

---

## P3 — Detect cycle and return cycle start

**Floyd's algorithm.** Once `slow == fast`, restart `slow` from head; advance both one-at-a-time; meeting point is the cycle start.

```java
static Node cycleStart(Node head) {
    Node slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            slow = head;
            while (slow != fast) { slow = slow.next; fast = fast.next; }
            return slow;
        }
    }
    return null;
}
```

---

## P4 — Remove n-th node from end

**Approach.** Two pointers, `n` apart. Walk both until `fast` reaches end; `slow` now points to predecessor of node-to-remove.

```java
static Node removeNthFromEnd(Node head, int n) {
    Node dummy = new Node(0); dummy.next = head;
    Node slow = dummy, fast = dummy;
    for (int i = 0; i < n + 1; i++) fast = fast.next;
    while (fast != null) { slow = slow.next; fast = fast.next; }
    slow.next = slow.next.next;
    return dummy.next;
}
```

---

## P5 — "Linked list over an array" — Josephus survivor

**Problem.** N people stand in a circle. Counting from person 1, every k-th is eliminated. Who's the survivor?

**Approach (linked-list-over-array).** `next[i]` = the next *alive* person after `i`.

**Java:**
```java
static int josephus(int n, int k) {
    int[] next = new int[n];
    for (int i = 0; i < n; i++) next[i] = (i + 1) % n;
    int cur = n - 1;
    while (next[cur] != cur) {
        for (int i = 0; i < k - 1; i++) cur = next[cur];
        next[cur] = next[next[cur]];
    }
    return cur;       // 0-indexed
}
```

**Rust:**
```rust
fn josephus(n: usize, k: usize) -> usize {
    let mut next: Vec<usize> = (1..=n).map(|i| i % n).collect();
    let mut cur = n - 1;
    while next[cur] != cur {
        for _ in 0..k - 1 { cur = next[cur]; }
        next[cur] = next[next[cur]];
    }
    cur
}
```

(There's also the closed-form recurrence `J(1) = 0; J(n) = (J(n-1) + k) % n`. Even faster.)

---

## P6 — Merge K sorted linked lists (heap-based)

**Approach.** Min-heap of (value, listIndex). Pop, extend output, push the next from that list.

```java
import java.util.*;

static Node mergeK(List<Node> lists) {
    PriorityQueue<Node> pq = new PriorityQueue<>((a, b) -> Integer.compare(a.val, b.val));
    for (Node h : lists) if (h != null) pq.add(h);
    Node dummy = new Node(0), tail = dummy;
    while (!pq.isEmpty()) {
        Node top = pq.poll();
        tail.next = top; tail = top;
        if (top.next != null) pq.add(top.next);
    }
    return dummy.next;
}
```

---

## Practice

- LeetCode 206, 92, 19, 25, 141, 142, 21, 23, 234 (palindrome list), 138 (random pointer copy)
- CF: linked-list-flavored problems are rare; the patterns appear in graph and offline-processing problems

---

**Next:** [04-stacks-monotonic](../04-stacks-monotonic/)
