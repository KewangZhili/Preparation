# 40 — Bit Manipulation

> Goal: tricks with bits — XOR, popcount, isolating bits, iterating subsets, fast set operations.

---

## 1. The basics

```java
n & (n - 1)              // clears the lowest set bit
n & -n                   // isolates the lowest set bit
n | (n + 1)              // sets the lowest 0 bit
n | (1 << i)             // set bit i
n & ~(1 << i)            // clear bit i
n ^ (1 << i)             // toggle bit i
(n >> i) & 1             // get bit i

Integer.bitCount(n)      // popcount
Integer.numberOfTrailingZeros(n)
Integer.numberOfLeadingZeros(n)
Integer.highestOneBit(n)
Integer.toBinaryString(n)
Long.bitCount(...)       // for long
```

---

## 2. The XOR magic

XOR properties:
- `a ^ a = 0`
- `a ^ 0 = a`
- Commutative + associative

These let you "find the unique element appearing once when others appear twice" trivially:
```java
int xor = 0; for (int x : a) xor ^= x;
```

XOR prefix sums work like sum prefix sums (since XOR is its own inverse):
```java
long[] xorPref = new long[n + 1];
for (int i = 0; i < n; i++) xorPref[i + 1] = xorPref[i] ^ a[i];
long rangeXor = xorPref[r + 1] ^ xorPref[l];
```

For "subarray with XOR equal to K", use the prefix-XOR + hash-map trick (analogous to subarray-sum-K).

---

## 3. Iterate over bits

```java
// Iterate set bits of mask
for (int m = mask; m > 0; m &= m - 1) {
    int bit = m & -m;        // value with only the lowest set bit
    int idx = Integer.numberOfTrailingZeros(bit);
    // ... process bit idx ...
}
```

```java
// Iterate over all subsets of `mask`
for (int s = mask; s > 0; s = (s - 1) & mask) {
    // s is a non-empty subset of mask
}
```

The second is the classic "3^n" iteration (covered in [27-dp-bitmask](../27-dp-bitmask/)).

---

## 4. Tricks

### 4.1 Power of 2

```java
boolean isPow2(int n) { return n > 0 && (n & (n - 1)) == 0; }
```

### 4.2 Round up to next power of 2

```java
int nextPow2(int n) {
    if (n <= 1) return 1;
    return Integer.highestOneBit(n - 1) << 1;
}
```

### 4.3 XOR swap (rarely useful, fun)

```java
a ^= b; b ^= a; a ^= b;     // swap without temp
```

### 4.4 Min/max via XOR

```java
int min(int a, int b) { return b ^ ((a ^ b) & -(a < b ? 1 : 0)); }   // pedagogical
```

Branchless min — useful in microbenchmarks; nothing in CP forces this.

### 4.5 Lowest set bit value

```java
int lowest = n & -n;       // e.g., for 12 (0b1100), gives 4 (0b0100)
```

This drives Fenwick tree navigation.

---

## 5. Bit DP / bitmask DP

Covered in [27-dp-bitmask](../27-dp-bitmask/). Use `int` masks for n ≤ 30, `long` for n ≤ 62.

---

## 6. Aspects to know

- [x] Set / clear / toggle / get bit
- [x] popcount, leading/trailing zeros
- [x] XOR properties; XOR prefix sums
- [x] Iterate set bits / subsets
- [x] Power-of-2 detection / rounding
- [x] Lowest-set-bit isolation (Fenwick; greedy bit picks)
- [x] Bitwise AND/OR/XOR over a range (sparse table for static)
- [x] Bitset acceleration of boolean DPs

---

**Next:** [problems.md](./problems.md), then [41-strings-z-kmp-hashing](../41-strings-z-kmp-hashing/).
