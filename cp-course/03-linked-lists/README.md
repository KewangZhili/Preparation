# 03 — Linked Lists

> Goal: know what a linked list is, why it almost never wins in CP, and the few problems where it's actually the right tool.

---

## 1. The brutal truth

In **competitive programming**, you almost never use linked lists. `Vec`/`ArrayList` beat them in cache locality and ergonomics. Most "linked list problems" you'll see are interview-style, not contest-style.

That said:
- Some classical problems are stated in terms of linked lists (Floyd's cycle detection, reverse-in-groups). The *technique* is what matters.
- Some structures (Eulerian path with node deletion, certain offline orderings) genuinely benefit from linked-list semantics. You usually emulate them with two arrays `prev[i]`, `next[i]`.

---

## 2. The structure

A singly linked list:
```
[v0 | next] -> [v1 | next] -> [v2 | next] -> null
```

Each node carries a value and a pointer to the next node. To insert/remove at the *head*: O(1). To insert/remove at an arbitrary node *given a pointer to it*: O(1). But if you only have an index, you walk: O(n).

In Rust, owned linked lists are notoriously awkward (ownership cycles). Most CP doesn't need them.

---

## 3. Java implementation (simple)

```java
class Node {
    int val;
    Node next;
    Node(int val) { this.val = val; }
}
```

Build from array:
```java
static Node fromArray(int[] a) {
    Node dummy = new Node(0), tail = dummy;
    for (int x : a) { tail.next = new Node(x); tail = tail.next; }
    return dummy.next;
}
```

Print:
```java
static void print(Node head) {
    StringBuilder sb = new StringBuilder();
    while (head != null) { sb.append(head.val).append(' '); head = head.next; }
    System.out.println(sb.toString().trim());
}
```

---

## 4. Rust implementation — the "intrusive arrays" trick

For CP, the cleanest pattern: store nodes in an array, use indices instead of pointers. This avoids `Rc<RefCell<...>>` chains and is also faster.

```rust
struct LL {
    val: Vec<i64>,
    next: Vec<i64>,    // -1 for null
}

impl LL {
    fn new() -> Self { Self { val: Vec::new(), next: Vec::new() } }
    fn push(&mut self, v: i64) -> usize {
        let i = self.val.len();
        self.val.push(v);
        self.next.push(-1);
        i
    }
}
```

For "remove element at position" semantics, maintain `prev[i]` and `next[i]` arrays:
```rust
let mut prev: Vec<i32> = (0..n as i32).map(|i| i - 1).collect();   // -1 for first
let mut next: Vec<i32> = (1..=n as i32).map(|i| if i == n as i32 { -1 } else { i }).collect();

fn remove(prev: &mut [i32], next: &mut [i32], i: usize) {
    let p = prev[i];
    let q = next[i];
    if p != -1 { next[p as usize] = q; }
    if q != -1 { prev[q as usize] = p; }
}
```

This idiom is useful for problems like "process nodes in some order; after processing, splice them out so neighbors become adjacent".

---

## 5. Standard linked-list problems (interview classics)

### 5.1 Reverse a linked list

```java
static Node reverse(Node head) {
    Node prev = null, cur = head;
    while (cur != null) {
        Node nxt = cur.next;
        cur.next = prev;
        prev = cur;
        cur = nxt;
    }
    return prev;
}
```

### 5.2 Detect cycle (Floyd's "tortoise and hare")

```java
static boolean hasCycle(Node head) {
    Node slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

### 5.3 Find middle node (slow/fast pointers)

```java
static Node middle(Node head) {
    Node slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    return slow;
}
```

### 5.4 Merge two sorted lists

```java
static Node merge(Node a, Node b) {
    Node dummy = new Node(0), tail = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; }
        else                { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = (a != null) ? a : b;
    return dummy.next;
}
```

---

## 6. When to use the LL idiom in CP

- **Eulerian path / circuit:** when traversing edges, you remove visited edges from each vertex's adjacency list. A doubly linked list (or just `nxt[i]` array) makes "advance to next unused edge" O(1).
- **Order problems** where you process elements and "skip over" deleted ones: a `next[]` array is faster than a `TreeSet`.
- **Eulerian-style permutations** where you frequently remove the first/last unprocessed element.

For everything else, prefer `Vec` / `ArrayDeque`.

---

## 7. Aspects to know

- [x] Build from array
- [x] Reverse
- [x] Detect cycle
- [x] Find middle
- [x] Merge two sorted
- [x] Reverse in groups of k
- [x] Floyd's cycle start finding
- [x] Index-based "linked list over an array" idiom

---

**Next:** [problems.md](./problems.md), then [04-stacks-monotonic](../04-stacks-monotonic/).
