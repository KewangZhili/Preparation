# 00 — Getting Started

> Goal: install the toolchain, write a fast-I/O template you'll reuse for every problem in this course, and learn the contest-time mechanics that beginners trip over.

---

## 1. Toolchain

### 1.1 Java

- **JDK 21** (the current LTS). Install Eclipse Temurin or use SDKMAN: `sdk install java 21.0.5-tem`.
- Editor: IntelliJ IDEA Community Edition. Set "JDK" in Project Structure to 21.
- Codeforces accepts Java 21 (`Java 21 64bit`).

### 1.2 Rust

- Install via `rustup`: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`.
- Stable channel — Codeforces runs `rustc 1.81+` at time of writing.
- Editor: VS Code + `rust-analyzer`.

Verify:
```
$ java --version
openjdk 21.0.5 ...
$ rustc --version
rustc 1.83.0 ...
```

---

## 2. The fast-I/O template (the most important code in this course)

Beginners on Codeforces lose problems to TLE *not because their algorithm is wrong* but because their I/O is slow. Internalize these templates.

### 2.1 Java — `Main.java`

```java
import java.io.*;
import java.util.*;

public class Main {

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StreamTokenizer in = new StreamTokenizer(br);
        StringBuilder out = new StringBuilder();

        in.nextToken(); int t = (int) in.nval;
        while (t-- > 0) {
            in.nextToken(); int n = (int) in.nval;
            long[] a = new long[n];
            for (int i = 0; i < n; i++) { in.nextToken(); a[i] = (long) in.nval; }

            long ans = solve(n, a);
            out.append(ans).append('\n');
        }

        System.out.print(out);
    }

    static long solve(int n, long[] a) {
        long s = 0;
        for (long x : a) s += x;
        return s;
    }
}
```

Why each piece:
- `BufferedReader` + `StreamTokenizer` reads input ~5–10× faster than `Scanner`.
- `StringBuilder` accumulates output. **One** `System.out.print(out)` at the end. Calling `System.out.println` per line in tight loops is **catastrophically slow**.
- `static long solve(...)` keeps the algorithm separate. Easier to read; easier to test.

A more flexible variant — read tokens lazily as needed:
```java
import java.io.*;
import java.util.*;

public class Main {
    static StreamTokenizer in;
    static StringBuilder out = new StringBuilder();

    static int  ni() throws IOException { in.nextToken(); return (int) in.nval; }
    static long nl() throws IOException { in.nextToken(); return (long) in.nval; }
    static String ns() throws IOException { in.nextToken(); return in.sval; }   // requires word mode

    public static void main(String[] args) throws IOException {
        in = new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));
        int t = ni();
        while (t-- > 0) solve();
        System.out.print(out);
    }

    static void solve() throws IOException {
        int n = ni();
        long[] a = new long[n];
        for (int i = 0; i < n; i++) a[i] = nl();
        long s = 0; for (long x : a) s += x;
        out.append(s).append('\n');
    }
}
```

For string-heavy problems, `StreamTokenizer` doesn't handle strings well by default. Use this hand-rolled scanner:

```java
import java.io.*;
import java.util.*;

public class Main {
    static final BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    static StringTokenizer st = new StringTokenizer("");
    static String next() throws IOException {
        while (!st.hasMoreTokens()) st = new StringTokenizer(br.readLine());
        return st.nextToken();
    }
    static int  ni() throws IOException { return Integer.parseInt(next()); }
    static long nl() throws IOException { return Long.parseLong(next()); }

    public static void main(String[] args) throws IOException {
        StringBuilder out = new StringBuilder();
        int t = ni();
        while (t-- > 0) {
            int n = ni();
            int k = ni();
            String s = next();
            // ... solve ...
            out.append(s.length()).append('\n');
        }
        System.out.print(out);
    }
}
```

This is the template I recommend you commit to memory. It handles ints, longs, strings cleanly and is fast enough for any contest constraint.

### 2.2 Rust — `src/main.rs`

```rust
use std::io::{self, Read, Write, BufWriter};

fn main() {
    let mut input = String::new();
    io::stdin().read_to_string(&mut input).unwrap();
    let stdout = io::stdout();
    let mut out = BufWriter::new(stdout.lock());

    let mut tok = input.split_ascii_whitespace();
    let mut ni = || tok.next().unwrap().parse::<i64>().unwrap();

    let t: usize = ni() as usize;
    for _ in 0..t {
        let n = ni() as usize;
        let a: Vec<i64> = (0..n).map(|_| ni()).collect();
        let ans: i64 = a.iter().sum();
        writeln!(out, "{}", ans).unwrap();
    }
}
```

Properties:
- One read of all stdin into a `String`.
- Lazy tokenization via `split_ascii_whitespace`.
- `BufWriter` flushes on drop at the end of `main`. Don't `println!` per line.

For really tight constraints (10^7+ tokens), parse bytes directly:
```rust
use std::io::{self, Read, Write, BufWriter};

struct Sc { buf: Vec<u8>, pos: usize }
impl Sc {
    fn new() -> Self { let mut buf = Vec::new(); io::stdin().read_to_end(&mut buf).unwrap(); Sc { buf, pos: 0 } }
    fn next<T: std::str::FromStr>(&mut self) -> T where T::Err: std::fmt::Debug {
        while self.pos < self.buf.len() && self.buf[self.pos].is_ascii_whitespace() { self.pos += 1; }
        let s = self.pos;
        while self.pos < self.buf.len() && !self.buf[self.pos].is_ascii_whitespace() { self.pos += 1; }
        std::str::from_utf8(&self.buf[s..self.pos]).unwrap().parse().unwrap()
    }
}

fn main() {
    let mut sc = Sc::new();
    let stdout = io::stdout();
    let mut out = BufWriter::new(stdout.lock());

    let t: usize = sc.next();
    for _ in 0..t {
        let n: usize = sc.next();
        let a: Vec<i64> = (0..n).map(|_| sc.next()).collect();
        writeln!(out, "{}", a.iter().sum::<i64>()).unwrap();
    }
}
```

Both forms are roughly C-speed. Pick whichever you remember faster.

---

## 3. Important Java contest gotchas

### 3.1 Integer overflow

`int` is 32-bit. `a * b` where both are around `10^5` overflows past `2.1 * 10^9`:
```java
long ans = (long) a * b;        // cast at least one before multiplying
```

Use `long` (64-bit, up to ~9.2 × 10^18) for sums, products, accumulators when in doubt.

### 3.2 `Arrays.sort` on `int[]` is dual-pivot quicksort — has O(n²) worst case

Codeforces "anti-quicksort" tests will TLE you. Workaround: shuffle then sort, or sort `Integer[]` (which uses TimSort):

```java
Integer[] b = new Integer[n];
for (int i = 0; i < n; i++) b[i] = a[i];
Arrays.sort(b);                 // guaranteed n log n via TimSort
```

Or:
```java
Random rng = new Random(42);
for (int i = n - 1; i > 0; i--) {
    int j = rng.nextInt(i + 1);
    int t = a[i]; a[i] = a[j]; a[j] = t;
}
Arrays.sort(a);                 // safe after random shuffle
```

### 3.3 `HashMap` is randomized — can be hashed against in adversarial tests

For `HashMap<Long, V>`, an attacker can construct keys that all hash to the same bucket and TLE you. Use `TreeMap` (O(log n) guaranteed) for adversarial-resistant code, or wrap your keys with a randomized salt:

```java
static final long SALT = ThreadLocalRandom.current().nextLong();
long key = realKey ^ SALT;       // safe to use HashMap<Long, V>
```

### 3.4 Recursion depth — stack overflow at ~10⁴

Default JVM stack supports ~10⁴ recursion depth before `StackOverflowError`. For deeper recursion (deep trees, DFS on long chains), either iterate or run on a separate thread with a bigger stack:

```java
public static void main(String[] args) throws Exception {
    Thread t = new Thread(null, Main::run, "main", 1 << 26);   // 64 MB stack
    t.start(); t.join();
}
static void run() { /* your real main */ }
```

### 3.5 String building inside a loop is O(n²)

```java
String s = "";
for (int i = 0; i < n; i++) s += i;     // O(n²)
```

Use `StringBuilder`:
```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < n; i++) sb.append(i);
String s = sb.toString();
```

---

## 4. Important Rust contest gotchas

### 4.1 Integer overflow

In **debug builds**, integer overflow panics. In **release builds** (Codeforces uses release), it wraps. Use `i64` early. For explicit semantics use `wrapping_add`, `checked_add`, `saturating_add`.

### 4.2 `usize` for indexing

`Vec` indexing requires `usize`. Cast freely:
```rust
let v: Vec<i64> = vec![...];
let i: i32 = 3;
let x = v[i as usize];
```

You'll write `as usize` everywhere. That's normal contest Rust.

### 4.3 `Vec::sort` is stable TimSort, `Vec::sort_unstable` is PDQsort — both `O(n log n)` worst-case

No anti-quicksort attacks like Java's `Arrays.sort(int[])`. Use `sort_unstable` if you don't need stability.

### 4.4 `HashMap` is randomized

Like Java's, but Rust's `HashMap<K, V>` uses SipHash by default — actually quite hash-DOS-resistant. You usually don't need to worry. For deterministic ordering, use `BTreeMap`.

### 4.5 Recursion depth

Default thread stack ~8 MB → ~10⁵ recursion depth. For deeper, either iterate or spawn a thread:
```rust
fn main() {
    std::thread::Builder::new()
        .stack_size(256 * 1024 * 1024)
        .spawn(real_main)
        .unwrap()
        .join()
        .unwrap();
}
fn real_main() { /* ... */ }
```

---

## 5. Submission discipline

Before submitting:

1. **Read the constraints.** What's `n`'s upper bound? `10^5` → O(n log n) is fine, O(n²) is dead. `10^9` → must be O(log n) or O(1). Different ranges suggest different algorithms.
2. **Read the time limit.** Codeforces typically 1–3 seconds. ~10^8 simple operations per second in Java/Rust. ~10^7 for heavy operations (HashMap ops, lambdas, BigInteger).
3. **Handle edge cases**: `n = 1`, empty inputs, all-equal, duplicates, negatives if signed, max values.
4. **Test locally on the sample**: paste sample input, verify output.
5. **Submit.**

If you get **WA**: read your code top-to-bottom slowly. 80% of the time you spot the bug. If you get **TLE**: re-check complexity. Are you doing nested loops where you shouldn't? Sorting inside a loop? `String + char` in a loop?

---

## 6. The general workflow

For each problem:
1. Read the problem twice. Underline constraints.
2. Make up small examples by hand. What's the answer for n = 1, 2, 3?
3. Identify the technique. (After working through this course, this gets fast.)
4. Sketch the algorithm in plain English. Verify it on the samples.
5. Code it up. Compile-test against the sample.
6. Submit.

Don't skip steps 1–4. Diving straight into code is the most common reason for repeated WAs.

---

## 7. Sample first problem

Codeforces 4A — Watermelon. (Trivial; just to verify your setup.)

> Pete and Billy bought a watermelon weighing `w` kilos. They want to divide it into two parts of even weights (not necessarily equal). Output `YES` or `NO`.

Java:
```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int w = Integer.parseInt(br.readLine().trim());
        System.out.println((w >= 4 && w % 2 == 0) ? "YES" : "NO");
    }
}
```

Rust:
```rust
use std::io::{self, Read};

fn main() {
    let mut s = String::new();
    io::stdin().read_to_string(&mut s).unwrap();
    let w: i64 = s.trim().parse().unwrap();
    println!("{}", if w >= 4 && w % 2 == 0 { "YES" } else { "NO" });
}
```

Submit both. Verify "Accepted" on Codeforces. Then move on to [01-arrays](../01-arrays/).

---

## 8. Try this

1. Submit Watermelon (4A) in both Java and Rust.
2. Submit "A+B" (1A) — trivial; just to confirm your I/O works for two-int input.
3. Adapt the Java template to read a string, reverse it, print it.
4. Adapt the Rust template to read `n`, then `n` integers, print their sum and average.

Move on when both submissions are AC and you can write the templates without looking.

---

**Next:** [01-arrays](../01-arrays/)
