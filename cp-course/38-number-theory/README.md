# 38 — Number Theory

> Goal: GCD, primes, sieve, modular arithmetic, modular inverse, CRT — the bag of math you need at 1500–2000.

---

## 1. GCD and LCM

```java
long gcd(long a, long b) { while (b != 0) { long t = a % b; a = b; b = t; } return a; }
long lcm(long a, long b) { return a / gcd(a, b) * b; }     // careful with overflow
```

`Math.gcd(a, b)` exists for `int` since Java 9 (as `IntMath` not in stdlib; just write your own).

For `long`, use the iterative form above. O(log min(a, b)).

---

## 2. Sieve of Eratosthenes — primes up to N

```java
boolean[] sieve(int N) {
    boolean[] isPrime = new boolean[N + 1];
    Arrays.fill(isPrime, true);
    isPrime[0] = isPrime[1] = false;
    for (int i = 2; (long) i * i <= N; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j <= N; j += i) isPrime[j] = false;
        }
    }
    return isPrime;
}
```

O(N log log N). Up to N ≈ 10⁷ in Java.

For factorization queries, precompute *smallest prime factor* (SPF):
```java
int[] spf = new int[N + 1];
for (int i = 2; i <= N; i++) {
    if (spf[i] == 0) {
        for (int j = i; j <= N; j += i)
            if (spf[j] == 0) spf[j] = i;
    }
}
// Factorize n in O(log n) using spf[]
```

---

## 3. Prime check / factorization for a single n

Trial division up to √n:
```java
boolean isPrime(long n) {
    if (n < 2) return false;
    for (long i = 2; i * i <= n; i++) if (n % i == 0) return false;
    return true;
}

List<Long> factorize(long n) {
    List<Long> out = new ArrayList<>();
    for (long i = 2; i * i <= n; i++) {
        while (n % i == 0) { out.add(i); n /= i; }
    }
    if (n > 1) out.add(n);
    return out;
}
```

For very large `n` (> 10^14), use **Miller-Rabin** for primality + **Pollard's rho** for factorization. Heavyweight; recognize the pattern.

---

## 4. Modular arithmetic

For `MOD = 10^9 + 7` (the canonical CP modulus):

```java
final long MOD = 1_000_000_007L;
long add(long a, long b) { long s = a + b; return s >= MOD ? s - MOD : s; }
long sub(long a, long b) { long s = a - b; return s < 0 ? s + MOD : s; }
long mul(long a, long b) { return a * b % MOD; }
```

Watch for negative inputs to `sub` — normalize first if needed.

---

## 5. Modular exponentiation

```java
long pow(long a, long b, long mod) {
    long r = 1 % mod;
    a %= mod;
    while (b > 0) {
        if ((b & 1) == 1) r = r * a % mod;
        a = a * a % mod;
        b >>= 1;
    }
    return r;
}
```

O(log b). Building block for modular inverse.

---

## 6. Modular inverse

For prime modulus `MOD`, `inv(a) = pow(a, MOD - 2, MOD)` (Fermat's little theorem). O(log MOD).

For non-prime modulus, use the **extended Euclidean algorithm**.

```java
long[] extGcd(long a, long b) {
    if (b == 0) return new long[]{a, 1, 0};
    long[] r = extGcd(b, a % b);
    return new long[]{r[0], r[2], r[1] - (a / b) * r[2]};
}
long modInv(long a, long m) {
    long[] r = extGcd((a % m + m) % m, m);
    if (r[0] != 1) return -1;     // inverse doesn't exist
    return ((r[1] % m) + m) % m;
}
```

---

## 7. Factorials mod p

For combinatorics, precompute factorials and their inverses:
```java
long[] fact, invFact;
void precomp(int n, long mod) {
    fact = new long[n + 1];
    invFact = new long[n + 1];
    fact[0] = 1;
    for (int i = 1; i <= n; i++) fact[i] = fact[i - 1] * i % mod;
    invFact[n] = pow(fact[n], mod - 2, mod);
    for (int i = n - 1; i >= 0; i--) invFact[i] = invFact[i + 1] * (i + 1) % mod;
}
long C(int n, int k) {
    if (k < 0 || k > n) return 0;
    return fact[n] * invFact[k] % MOD * invFact[n - k] % MOD;
}
```

O(n) precomp + O(1) per query. Module [39](../39-combinatorics-modular/) goes deeper.

---

## 8. Chinese Remainder Theorem (CRT)

Given pairs `(a_i, m_i)`, find `x` such that `x ≡ a_i mod m_i` for all i.

For coprime moduli, the answer is unique mod `M = product(m_i)`. Recursive merge:
```
merge((a1, m1), (a2, m2)) = (a, m1*m2) where a ≡ a1 mod m1, a ≡ a2 mod m2.
```

Solve via extended Euclidean. Heavier than 1800; recognize.

---

## 9. Aspects to know

- [x] GCD / LCM (iterative)
- [x] Sieve of Eratosthenes
- [x] Smallest-prime-factor sieve
- [x] Trial division factorization
- [x] Modular arithmetic (add, sub, mul)
- [x] Modular exponentiation
- [x] Modular inverse (Fermat for prime; ext-gcd for general)
- [x] Factorials + inverses for nCr mod p
- [x] CRT (recognize)
- [x] Euler's totient (φ) — recognize
- [x] Miller-Rabin / Pollard's rho — recognize

---

**Next:** [problems.md](./problems.md), then [39-combinatorics-modular](../39-combinatorics-modular/).
