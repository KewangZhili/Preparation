# Module 28 — Competitive Programming in Rust

> Goal: write fast, correct Rust for contests. Codeforces, AtCoder, and LeetCode all support Rust. After this module you have a tight personal toolkit and don't get TLE'd by trivial things like buffered I/O.

---

## 1. The contest template

Save as `src/main.rs`:

```rust
use std::io::{self, BufRead, Write, BufWriter};

fn main() {
    let stdin = io::stdin();
    let stdout = io::stdout();
    let mut out = BufWriter::new(stdout.lock());

    let mut input = String::new();
    stdin.lock().read_to_string(&mut input).unwrap();
    let mut it = input.split_ascii_whitespace();

    let mut next = || it.next().unwrap();
    let parse = |s: &str| s.parse::<i64>().unwrap();

    let t: usize = parse(next()).try_into().unwrap();
    for _ in 0..t {
        let n: usize = parse(next()).try_into().unwrap();
        let xs: Vec<i64> = (0..n).map(|_| parse(next())).collect();
        let ans: i64 = xs.iter().sum();
        writeln!(out, "{}", ans).unwrap();
    }
}
```

Wait — that uses `Read::read_to_string` which we haven't imported. Cleaner template:

```rust
use std::io::{self, Read, Write, BufWriter};

fn main() {
    let mut input = String::new();
    io::stdin().read_to_string(&mut input).unwrap();
    let stdout = io::stdout();
    let mut out = BufWriter::new(stdout.lock());

    let mut tokens = input.split_ascii_whitespace();
    let mut next = || tokens.next().unwrap();
    let next_i64 = |s: &str| s.parse::<i64>().unwrap();

    let t: usize = next().parse().unwrap();
    for _ in 0..t {
        solve(&mut tokens, &mut out);
    }
}

fn solve<'a, I: Iterator<Item = &'a str>>(tokens: &mut I, out: &mut impl Write) {
    let n: usize = tokens.next().unwrap().parse().unwrap();
    let xs: Vec<i64> = (0..n).map(|_| tokens.next().unwrap().parse().unwrap()).collect();
    let ans: i64 = xs.iter().sum();
    writeln!(out, "{}", ans).unwrap();
}
```

The shape:
- Read **all** input into a `String` once (one syscall).
- Split into whitespace-separated tokens lazily.
- Parse on demand.
- Write through a `BufWriter` (don't flush per line).

This is fast enough for any contest constraint. Calling `println!` per output line and using `Scanner`-style line-by-line input is **catastrophically slow** under contest time limits.

---

## 2. Fast input — alternatives

For really tight constraints, byte-level parsing is faster:

```rust
use std::io::{self, Read};

struct Scanner {
    buffer: Vec<u8>,
    pos: usize,
}

impl Scanner {
    fn new() -> Self {
        let mut buf = Vec::new();
        io::stdin().read_to_end(&mut buf).unwrap();
        Scanner { buffer: buf, pos: 0 }
    }

    fn next<T: std::str::FromStr>(&mut self) -> T where T::Err: std::fmt::Debug {
        while self.pos < self.buffer.len() && self.buffer[self.pos].is_ascii_whitespace() {
            self.pos += 1;
        }
        let start = self.pos;
        while self.pos < self.buffer.len() && !self.buffer[self.pos].is_ascii_whitespace() {
            self.pos += 1;
        }
        std::str::from_utf8(&self.buffer[start..self.pos]).unwrap().parse().unwrap()
    }
}
```

Use:
```rust
let mut sc = Scanner::new();
let n: usize = sc.next();
let xs: Vec<i64> = (0..n).map(|_| sc.next()).collect();
```

Even faster: parse integers directly from bytes (skip the UTF-8 step).

---

## 3. Fast output

Always use `BufWriter`:
```rust
let stdout = io::stdout();
let mut out = BufWriter::new(stdout.lock());
writeln!(out, "{}", n).unwrap();
```

Or build the entire output as a `String` and print once at the end:
```rust
let mut output = String::new();
for ans in answers {
    use std::fmt::Write as _;
    writeln!(&mut output, "{}", ans).unwrap();
}
print!("{}", output);
```

Don't `println!` per line in tight loops. The buffer must flush on drop (or explicit `.flush()?`) — `BufWriter` does this when it goes out of scope at the end of main.

---

## 4. Primitive arrays beat `Vec` in inner loops

For known-size hot data, prefer `[T; N]`. `Vec` has a small overhead per allocation; arrays are pure stack values.

For graphs, use **adjacency arrays** (flat-array style) over `Vec<Vec<usize>>`:

```rust
let m_edges = m * 2;     // each undirected edge stored twice
let mut head: Vec<i32> = vec![-1; n];
let mut next: Vec<i32> = vec![-1; m_edges];
let mut to: Vec<i32> = vec![0; m_edges];
let mut e = 0usize;

let mut add_edge = |u: usize, v: usize, head: &mut [i32], next: &mut [i32], to: &mut [i32], e: &mut usize| {
    to[*e] = v as i32;
    next[*e] = head[u];
    head[u] = *e as i32;
    *e += 1;
};

// later, traverse from u:
let mut e = head[u];
while e != -1 {
    let v = to[e as usize] as usize;
    // ...
    e = next[e as usize];
}
```

Big constant-factor speedup over `Vec<Vec<usize>>` due to memory locality.

---

## 5. Useful primitive operations

```rust
// Integer overflow handling
i32::MAX.checked_add(1)             // Option<i32>: None on overflow
i32::MAX.wrapping_add(1)            // wraps
i32::MAX.saturating_add(1)          // clamps to MAX

// Modular arithmetic
fn pow_mod(mut a: u64, mut e: u64, m: u64) -> u64 {
    let mut r = 1u64;
    a %= m;
    while e > 0 {
        if e & 1 == 1 { r = r * a % m; }
        a = a * a % m;
        e >>= 1;
    }
    r
}

// Bit tricks
let bits = (1u64..=n).count_ones();
let leading = n.leading_zeros();
let trailing = n.trailing_zeros();
```

---

## 6. Common data structures

### 6.1 BinaryHeap (priority queue)

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

let mut max_heap: BinaryHeap<i64> = BinaryHeap::new();
max_heap.push(5); max_heap.push(3); max_heap.push(8);
max_heap.peek();    // Some(&8)
max_heap.pop();     // Some(8)

// Min-heap via Reverse
let mut min_heap: BinaryHeap<Reverse<i64>> = BinaryHeap::new();
min_heap.push(Reverse(5));
let smallest = min_heap.pop().unwrap().0;
```

### 6.2 BTreeSet / BTreeMap for sorted operations

```rust
use std::collections::BTreeSet;

let mut s: BTreeSet<i64> = BTreeSet::new();
s.insert(3); s.insert(1); s.insert(5);
s.range(2..=10);                    // sorted, in range
let lower = s.range(..=3).next_back();  // largest ≤ 3
let upper = s.range(3..).next();         // smallest ≥ 3
```

### 6.3 HashMap counter

```rust
use std::collections::HashMap;
let mut counts: HashMap<i32, u64> = HashMap::new();
for &x in &xs { *counts.entry(x).or_insert(0) += 1; }
```

### 6.4 Sort

```rust
let mut xs = vec![3, 1, 4, 1, 5];
xs.sort();                          // ascending
xs.sort_by(|a, b| b.cmp(a));        // descending
xs.sort_by_key(|x| x.field);
xs.sort_unstable();                 // faster, doesn't preserve order of equal elements

// Stable for objects where equal-by-key matters
xs.sort_by_key(|x| x.score);
```

---

## 7. Algorithmic templates

### 7.1 Binary search on integers

```rust
let mut lo = 0i64;
let mut hi = n as i64;
while lo < hi {
    let mid = lo + (hi - lo) / 2;
    if predicate(mid) { hi = mid; } else { lo = mid + 1; }
}
// lo == hi == smallest x where predicate is true
```

### 7.2 Iterative DFS (avoids stack overflow on deep recursion)

Default stack ~8MB → ~10⁵ recursion depth before SO. For deeper:

```rust
let mut stack: Vec<(usize, usize)> = Vec::with_capacity(n);   // (node, index in children)
let mut visited = vec![false; n];
stack.push((root, 0));
visited[root] = true;

while let Some(&(u, idx)) = stack.last() {
    if idx < children[u].len() {
        let i = idx;
        stack.last_mut().unwrap().1 += 1;
        let v = children[u][i];
        if !visited[v] {
            visited[v] = true;
            stack.push((v, 0));
        }
    } else {
        // leaving u (post-order)
        stack.pop();
    }
}
```

### 7.3 Fenwick tree (BIT)

```rust
struct Bit { tree: Vec<i64> }

impl Bit {
    fn new(n: usize) -> Self { Bit { tree: vec![0; n + 1] } }
    fn update(&mut self, mut i: usize, delta: i64) {
        while i < self.tree.len() {
            self.tree[i] += delta;
            i += i & i.wrapping_neg();
        }
    }
    fn query(&self, mut i: usize) -> i64 {
        let mut s = 0;
        while i > 0 { s += self.tree[i]; i &= i - 1; }
        s
    }
}
```

Note: Rust's `usize` doesn't have a clean `i & -i`; use `i & i.wrapping_neg()`.

### 7.4 Disjoint-set union (DSU)

```rust
struct Dsu { parent: Vec<usize>, rank: Vec<u32> }

impl Dsu {
    fn new(n: usize) -> Self { Dsu { parent: (0..n).collect(), rank: vec![0; n] } }
    fn find(&mut self, x: usize) -> usize {
        if self.parent[x] != x { let p = self.parent[x]; self.parent[x] = self.find(p); }
        self.parent[x]
    }
    fn union(&mut self, a: usize, b: usize) -> bool {
        let (a, b) = (self.find(a), self.find(b));
        if a == b { return false; }
        if self.rank[a] < self.rank[b] { self.parent[a] = b; }
        else if self.rank[a] > self.rank[b] { self.parent[b] = a; }
        else { self.parent[b] = a; self.rank[a] += 1; }
        true
    }
}
```

---

## 8. Common Rust contest gotchas

- **Integer overflow.** Debug builds panic; release wraps. Most contest judges build in release. Use `i64`/`u64` early.
- **`usize` for indexing.** Cast `i32`/`i64` to `usize` for `xs[i]`. `as usize` everywhere is normal contest code.
- **`Vec` indexing panics on OOB.** No silent UB. Slightly more guard checks than C++, but optimizers usually eliminate them in inner loops.
- **String slicing requires UTF-8 boundaries.** Don't slice arbitrary byte indices on a `String` — use `bytes()` or `as_bytes()` for byte-level work.
- **`HashMap` is randomized.** For deterministic iteration, use `BTreeMap`.
- **`f64::sqrt` etc. use the math library.** No special imports needed for basic math; for `gcd`/`lcm` use crate `num-integer` or hand-roll.
- **Recursion depth ~10⁵.** Iterate or set stack. Codeforces lets you spawn a thread with bigger stack:
  ```rust
  fn main() {
      std::thread::Builder::new()
          .stack_size(256 * 1024 * 1024)
          .spawn(real_main)
          .unwrap()
          .join()
          .unwrap();
  }
  ```

---

## 9. Sort timing

`Vec::sort` uses TimSort (stable). `Vec::sort_unstable` uses pattern-defeating quicksort (PDQ) — guaranteed `O(n log n)` worst case in modern Rust (no anti-quicksort attacks like Java's old `Arrays.sort(int[])`). Use `sort_unstable` when you don't need stability.

---

## 10. Output flushing — common bug

If the buffered output isn't fully flushed before `main` exits, you lose output. `BufWriter`'s `Drop` flushes — so as long as your `BufWriter` goes out of scope normally, you're fine. But if you `std::process::exit(0)` early, destructors don't run. Either avoid `process::exit` or flush manually:
```rust
out.flush().unwrap();
```

---

## 11. Sample contest solution

Two-sum-style: for each pair (i, j) with i < j and `xs[i] + xs[j] == k`, count.

```rust
use std::io::{self, Read, Write, BufWriter};
use std::collections::HashMap;

fn main() {
    let mut input = String::new();
    io::stdin().read_to_string(&mut input).unwrap();
    let stdout = io::stdout();
    let mut out = BufWriter::new(stdout.lock());

    let mut tokens = input.split_ascii_whitespace();
    let n: usize = tokens.next().unwrap().parse().unwrap();
    let k: i64 = tokens.next().unwrap().parse().unwrap();

    let xs: Vec<i64> = (0..n).map(|_| tokens.next().unwrap().parse().unwrap()).collect();

    let mut seen: HashMap<i64, u64> = HashMap::new();
    let mut count: u64 = 0;
    for &x in &xs {
        if let Some(&c) = seen.get(&(k - x)) { count += c; }
        *seen.entry(x).or_insert(0) += 1;
    }

    writeln!(out, "{}", count).unwrap();
}
```

---

## 12. Tips

- **Submit a `Hello, world` first** to confirm the judge accepts your Rust setup.
- **Use `i64` by default** unless you know things fit in `i32`.
- **Pre-collect** small constants into `Vec` rather than recomputing inside loops.
- **`#[inline]`** on hot small fns sometimes helps, though the compiler usually inlines automatically.
- **Profile locally** — `time ./solution < input.txt` is fine for contest needs.

---

## 13. Try this

1. Solve a Codeforces problem. First with line-by-line input (`BufRead::read_line`), then with the buffered-token template. Compare runtimes.
2. Implement Dijkstra with a `BinaryHeap<Reverse<(u64, u32)>>`. Use the adjacency-array layout from §4.
3. Reproduce a recursion-depth `StackOverflow` at depth ~50 000. Apply the `thread::Builder::stack_size` trick.
4. Build a Fenwick-tree solution to a range-sum-with-point-updates problem.

---

That's the last module. You've now covered Rust from first principles through enterprise-grade async services to monorepo navigation and contest tricks.

— **Back to [README](./README.md)**
