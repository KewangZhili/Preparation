# 23 — Greedy — Problems

---

## P1 — Activity selection / interval scheduling

(See README.)

---

## P2 — Jump game (max reach greedy)

**Problem.** Array `a[]`, `a[i]` = max jump length from `i`. Can you reach `n - 1`?

**Greedy.** Track max reachable index. If you ever reach a position > current max, fail.

```java
static boolean canJump(int[] a) {
    int maxReach = 0;
    for (int i = 0; i < a.length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.max(maxReach, i + a[i]);
    }
    return true;
}
```

LeetCode 55.

---

## P3 — Jump game II (min jumps)

**Problem.** Same setup; find the minimum number of jumps to reach the end.

**Greedy.** "BFS in disguise": extend `currentEnd` to `farthest` once `i == currentEnd`.

```java
static int minJumps(int[] a) {
    int jumps = 0, currentEnd = 0, farthest = 0;
    for (int i = 0; i < a.length - 1; i++) {
        farthest = Math.max(farthest, i + a[i]);
        if (i == currentEnd) {
            jumps++;
            currentEnd = farthest;
        }
    }
    return jumps;
}
```

LeetCode 45.

---

## P4 — Minimum platforms (max overlapping intervals)

**Problem.** Train arrival/departure times. Min platforms needed so that no two trains share at any moment.

**Approach.** Sort all events. Sweep: arrival → +1, departure → -1; track max running count.

```java
static int minPlatforms(int[] arr, int[] dep) {
    int n = arr.length;
    Arrays.sort(arr); Arrays.sort(dep);
    int i = 0, j = 0, cur = 0, best = 0;
    while (i < n) {
        if (arr[i] <= dep[j]) { cur++; i++; }
        else { cur--; j++; }
        best = Math.max(best, cur);
    }
    return best;
}
```

---

## P5 — Gas station (circular)

**Problem.** N gas stations on a circle; tank holds enough for the full loop. `gas[i]` and `cost[i]`. Find a starting station to complete the loop, or -1.

**Greedy.** If total `gas - cost` < 0, impossible. Otherwise, the answer is the unique station after the cumulative-deficit-min point.

```java
static int canCompleteCircuit(int[] gas, int[] cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.length; i++) {
        int diff = gas[i] - cost[i];
        total += diff;
        tank += diff;
        if (tank < 0) { tank = 0; start = i + 1; }
    }
    return total >= 0 ? start : -1;
}
```

LeetCode 134.

---

## P6 — Minimum number of arrows to burst balloons

**Problem.** Balloons as intervals. Each arrow shot at point `x` bursts all intervals containing `x`. Min arrows.

**Greedy.** Sort by end point. Shoot at end of first; skip all bursting; repeat.

```java
static int findMinArrowShots(int[][] iv) {
    Arrays.sort(iv, (a, b) -> Integer.compare(a[1], b[1]));
    int arrows = 1, last = iv[0][1];
    for (int i = 1; i < iv.length; i++) {
        if (iv[i][0] > last) { arrows++; last = iv[i][1]; }
    }
    return arrows;
}
```

LeetCode 452.

---

## P7 — Job sequencing with deadlines (DSU "next available")

(Sketch — combine [12-dsu](../12-dsu/) and the greedy "sort by profit" technique.)

```java
// jobs[i] = {deadline, profit}; sorted by profit desc
DSU nxt = new DSU(maxDeadline + 1);     // nxt[x] = smallest free slot ≤ x
long total = 0;
for (int[] j : jobs) {
    int slot = nxt.find(j[0]);
    if (slot >= 1) {
        total += j[1];
        nxt.union(slot, slot - 1);       // mark slot used; next free is one earlier
    }
}
```

---

## P8 — Reorganize string

(See [07](../07-heaps-priority-queue/problems.md) P6 — heap-based greedy.)

---

## Practice

- LeetCode 55, 45, 134, 452, 763 (partition labels), 1029, 56, 252, 253, 621
- CF 1095C — Powers of Two
- CF 1148B — Born This Way
- CF 1131C — Birthday
- CF 1230B / C / D
- CF 1296D — Fight with Monsters

---

**Next:** [24-dp-introduction](../24-dp-introduction/)
