# 45 — Meet in the Middle — Problems

---

## P1 — Subset sum exists (n ≤ 40)

(See README.)

---

## P2 — Closest subset sum to K

For each left sum, find right sum closest to `K - leftSum`. Track min diff.

---

## P3 — 4-sum in two arrays

LeetCode 454.

```java
HashMap<Integer, Integer> seen = new HashMap<>();
for (int x : A) for (int y : B) seen.merge(x + y, 1, Integer::sum);
int count = 0;
for (int x : C) for (int y : D) count += seen.getOrDefault(-(x + y), 0);
```

---

## Practice

- LeetCode 454, 1755 (closest subset sum)
- CF 525E — Anya and Cubes
- CF 1006F — Xor-Paths
- AtCoder ABC 184F — Programming Contest

---

**Next:** [46-binary-search-on-answer](../46-binary-search-on-answer/)
