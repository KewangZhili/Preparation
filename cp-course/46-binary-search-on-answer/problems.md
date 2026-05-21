# 46 — Binary Search on Answer — Problems

---

## P1 — Aggressive cows / minimum max distance

(See [17](../17-binary-search/problems.md) P7.)

---

## P2 — Allocate books

(See [17](../17-binary-search/problems.md) P6.)

---

## P3 — Bouquets

(See README.)

---

## P4 — Capacity to ship within D days

LeetCode 1011.

```java
static int shipWithinDays(int[] w, int D) {
    int lo = Arrays.stream(w).max().getAsInt();
    int hi = Arrays.stream(w).sum();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canShip(w, D, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
static boolean canShip(int[] w, int D, int cap) {
    int days = 1, cur = 0;
    for (int x : w) {
        if (cur + x > cap) { days++; cur = 0; }
        cur += x;
    }
    return days <= D;
}
```

---

## P5 — Koko eating bananas

LeetCode 875. BS on K (eating speed).

---

## P6 — Magnetic force between balls (max-min separation)

LeetCode 1552.

---

## Practice

- LeetCode 1482, 1011, 875, 1552, 1283 (smallest divisor), 410 (split array, again)
- CF 1118D2 — Coffee and Coursework (BS on answer + sort)
- CF 1118D1 same
- CF 670D — Magic Powder
- CF 1132D — Stressful Training
- CF 1117C — Magic Ship

---

**Next:** [47-cp-patterns-tricks](../47-cp-patterns-tricks/)
