# 43 — Geometry — Problems

---

## P1 — Polygon area

(See README — shoelace.)

---

## P2 — Number of points strictly inside a triangle (Pick's theorem)

`Area = I + B/2 - 1` where `I` = interior lattice points, `B` = boundary lattice points.

`B` for a segment between integer endpoints `(x1, y1)–(x2, y2)` equals `gcd(|dx|, |dy|) + 1`. Sum over edges, subtract n vertices.

`I = Area - B/2 + 1`.

---

## P3 — Convex hull

(See README.)

---

## P4 — Closest pair of points (D&C O(n log n))

(Sketch; use a sweep-line with sorted-by-y "active set" inside divide-and-conquer.)

For a simple O(n log² n) approach, sort by x; recurse; merge in O(n log n).

For 1800, often a brute O(n²) is enough if `n ≤ 5000`.

---

## Practice

- LeetCode 587 (convex hull), 149 (max points on a line)
- CF 437B — The Child and Set (off-topic)
- CF 615C, 1188D (geometry-flavored)
- AtCoder ABC 197D (rotation around point)

---

**Next:** [44-game-theory](../44-game-theory/)
