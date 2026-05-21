# 38 — Number Theory — Problems

---

## P1 — GCD of array

```java
long g = 0;
for (long x : a) g = gcd(g, x);
```

---

## P2 — Count primes ≤ N

(See sieve in README.)

LeetCode 204.

---

## P3 — Prime factorization

(See README.)

---

## P4 — Modular exponentiation `(a^b) mod m`

(See README — used in 80% of contest problems with mod constraints.)

---

## P5 — Find unique number that appears once (XOR variants)

(In [01-arrays](../01-arrays/) — XOR is a related discrete operation but not really number theory.)

---

## P6 — Number of divisors of n

```java
long countDivisors(long n) {
    long count = 0;
    for (long i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            count++;
            if (i != n / i) count++;
        }
    }
    return count;
}
```

For all numbers up to N: linear sieve in O(N log N).

---

## P7 — Sum of divisors

Like P6 but accumulate divisors.

For all numbers up to N: O(N log N) via "for each i, add to multiples".

---

## P8 — nCr mod p (with precomputed factorials)

(See README.)

---

## Practice

- LeetCode 204, 326 (power of three), 50 (pow)
- CF 230B — T-primes (sieve)
- CF 17A — Noldbach problem (sieve)
- CF 26A — Almost Prime
- CF 935D — Fafa and Ancient Mathematics (modular)
- CF 615D — Multipliers (number theory + mod)

---

**Next:** [39-combinatorics-modular](../39-combinatorics-modular/)
