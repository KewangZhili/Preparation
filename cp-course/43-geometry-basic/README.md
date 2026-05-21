# 43 — Computational Geometry Basics

> Goal: cross product, segment intersection, polygon area, convex hull. Geometry shows up in ~10% of contests; recognize and have templates.

---

## 1. Points and vectors

```java
class P {
    long x, y;
    P(long x, long y) { this.x = x; this.y = y; }
    P sub(P o) { return new P(x - o.x, y - o.y); }
    long cross(P o) { return x * o.y - y * o.x; }
    long dot(P o)   { return x * o.x + y * o.y; }
    long norm2()    { return x * x + y * y; }
}
```

Use `long` (or `BigInteger` for very large coords) to avoid overflow on cross products.

---

## 2. Cross product — orientation

`cross(B - A, C - A)`:
- > 0 → C is left of AB (counter-clockwise turn).
- < 0 → C is right (clockwise).
- = 0 → collinear.

This is the workhorse for orientation, segment intersection, convex hull.

```java
int orient(P a, P b, P c) {
    long v = b.sub(a).cross(c.sub(a));
    return Long.compare(v, 0);
}
```

---

## 3. Segment intersection

Two segments AB and CD intersect iff:
- A and B are on opposite sides of CD, AND
- C and D are on opposite sides of AB.

Plus collinear-overlap edge cases.

```java
boolean intersect(P a, P b, P c, P d) {
    int o1 = orient(a, b, c), o2 = orient(a, b, d);
    int o3 = orient(c, d, a), o4 = orient(c, d, b);
    if (o1 != o2 && o3 != o4) return true;
    // collinear cases
    if (o1 == 0 && onSegment(a, b, c)) return true;
    if (o2 == 0 && onSegment(a, b, d)) return true;
    if (o3 == 0 && onSegment(c, d, a)) return true;
    if (o4 == 0 && onSegment(c, d, b)) return true;
    return false;
}
boolean onSegment(P a, P b, P c) {        // is c on segment ab (assume collinear)
    return Math.min(a.x, b.x) <= c.x && c.x <= Math.max(a.x, b.x)
        && Math.min(a.y, b.y) <= c.y && c.y <= Math.max(a.y, b.y);
}
```

---

## 4. Polygon area (shoelace formula)

```java
double polygonArea(P[] poly) {
    long s = 0;
    int n = poly.length;
    for (int i = 0; i < n; i++) {
        P a = poly[i], b = poly[(i + 1) % n];
        s += a.x * b.y - a.y * b.x;
    }
    return Math.abs(s) / 2.0;
}
```

For integer-area polygons, `s` is twice the area; divide carefully (or keep as `2*area` to avoid floats).

---

## 5. Convex hull (Andrew's monotone chain)

```java
P[] convexHull(P[] pts) {
    int n = pts.length;
    Arrays.sort(pts, (a, b) -> a.x != b.x ? Long.compare(a.x, b.x) : Long.compare(a.y, b.y));
    P[] hull = new P[2 * n];
    int k = 0;
    // lower hull
    for (int i = 0; i < n; i++) {
        while (k >= 2 && hull[k-2].sub(hull[k-1]).cross(pts[i].sub(hull[k-1])) <= 0) k--;
        hull[k++] = pts[i];
    }
    // upper hull
    int lower = k + 1;
    for (int i = n - 2; i >= 0; i--) {
        while (k >= lower && hull[k-2].sub(hull[k-1]).cross(pts[i].sub(hull[k-1])) <= 0) k--;
        hull[k++] = pts[i];
    }
    return Arrays.copyOf(hull, k - 1);
}
```

O(n log n).

---

## 6. Aspects to know

- [x] Point / vector ops
- [x] Cross product → orientation
- [x] Segment intersection
- [x] Polygon area (shoelace)
- [x] Convex hull (Andrew's monotone chain)
- [x] Closest pair of points (D&C, [22](../22-divide-and-conquer/))
- [x] Point-in-polygon (winding / ray casting)
- [x] Rotating calipers (recognize)
- [x] Half-plane intersection (recognize)

---

**Next:** [problems.md](./problems.md), then [44-game-theory](../44-game-theory/).
