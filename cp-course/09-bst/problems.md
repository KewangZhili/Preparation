# 09 — BST — Problems

---

## P1 — Validate BST

**Approach.** Recursive with min/max bounds.

```java
boolean isBST(Node n, long lo, long hi) {
    if (n == null) return true;
    if (n.val <= lo || n.val >= hi) return false;
    return isBST(n.left, lo, n.val) && isBST(n.right, n.val, hi);
}
boolean isValid(Node root) { return isBST(root, Long.MIN_VALUE, Long.MAX_VALUE); }
```

---

## P2 — K-th smallest in BST

**Approach.** Inorder traversal; stop at the k-th element.

```java
int idx, ans;
int kthSmallest(Node root, int k) {
    idx = 0; ans = -1;
    inorder(root, k);
    return ans;
}
void inorder(Node n, int k) {
    if (n == null || ans != -1) return;
    inorder(n.left, k);
    if (++idx == k) { ans = n.val; return; }
    inorder(n.right, k);
}
```

---

## P3 — LCA in BST

**Approach.** Walk down from root: if both `a, b < n.val`, go left; if both `>`, go right; otherwise `n` is the LCA.

```java
Node lcaBST(Node n, int a, int b) {
    while (n != null) {
        if (a < n.val && b < n.val) n = n.left;
        else if (a > n.val && b > n.val) n = n.right;
        else return n;
    }
    return null;
}
```

---

## P4 — Insert into BST

```java
Node insert(Node root, int v) {
    if (root == null) return new Node(v);
    if (v < root.val) root.left = insert(root.left, v);
    else if (v > root.val) root.right = insert(root.right, v);
    return root;
}
```

---

## P5 — Range count using `TreeSet`

**Problem.** Many queries: count of inserted values in `[l, r]`.

**Java:**
```java
TreeMap<Long, Long> count = new TreeMap<>();      // value -> total count up to this value (rare pattern)
// Better: maintain a Fenwick tree (see module 14).
```

In Java, `TreeSet` doesn't give you "count of elements ≤ x" in O(log n). Use Fenwick tree.

A simpler use:
```java
TreeMap<Long, Integer> ms = new TreeMap<>();
ms.merge(x, 1, Integer::sum);              // insert
int countInRange(long l, long r) {         // O(k) where k = # distinct keys in range
    int c = 0;
    for (Map.Entry<Long, Integer> e : ms.subMap(l, true, r, true).entrySet()) c += e.getValue();
    return c;
}
```

Useful when there aren't many distinct keys.

---

## P6 — "Smallest larger than x" on a multiset (offline & online)

**Use case.** Given a stream of inserts and queries "find the smallest `y > x` currently in the set". `TreeSet`/`BTreeSet` `ceiling`/`range` solve it directly.

**Java:**
```java
TreeSet<Long> s = new TreeSet<>();
s.add(5L); s.add(7L); s.add(3L);
Long ans = s.higher(5L);    // 7
```

**Rust:**
```rust
use std::collections::BTreeSet;
let mut s: BTreeSet<i64> = BTreeSet::new();
s.insert(5); s.insert(7); s.insert(3);
let ans = s.range((std::ops::Bound::Excluded(5), std::ops::Bound::Unbounded)).next();
// or simpler: s.range(6..).next()
```

---

## Practice

- LeetCode 98 (validate), 230 (kth), 235 (LCA in BST), 700 (search), 701 (insert), 450 (delete), 285 (inorder successor)
- CF 13E, 1311E (BST-flavored)
- CF 1175D, 1183D (TreeMap range tricks)

---

**Next:** [10-tries](../10-tries/)
