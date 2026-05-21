# 44 — Game Theory — Problems

---

## P1 — Standard Nim

```java
int xor = 0;
for (int p : piles) xor ^= p;
return xor != 0 ? "first wins" : "second wins";
```

---

## P2 — Subtraction game pattern

**Problem.** Pile of n; each turn remove `k ∈ {1, 3, 4}`. Loser can't move. Find winning positions.

```java
boolean[] win = new boolean[n + 1];
int[] moves = {1, 3, 4};
for (int i = 1; i <= n; i++)
    for (int k : moves) if (i >= k && !win[i - k]) { win[i] = true; break; }
```

---

## Practice

- CF 305E — Playing with Permutations (Nim-style)
- CF 1217E — Sum Queries (off-topic)
- CF 1149D — Abandoning Roads (off-topic)
- CF 786A — Berzerk (Grundy)
- AtCoder Educational DP Contest K (Stones)

---

**Next:** [45-meet-in-middle](../45-meet-in-middle/)
