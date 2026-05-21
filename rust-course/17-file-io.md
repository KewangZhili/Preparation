# Module 17 — File I/O

> Goal: read and write files, walk directories, handle binary and text data, choose the right API for the size and shape of the work. Master `Path`/`PathBuf`, the `Read`/`Write` traits, buffered I/O, and the `std::fs` conveniences.

---

## 1. Two ways: convenience vs streams

For most code, `std::fs` convenience functions are enough:
- `fs::read_to_string(path)` — entire file as `String`.
- `fs::read(path)` — entire file as `Vec<u8>`.
- `fs::write(path, contents)` — overwrite or create.

For larger files or streaming work, use the trait-based approach:
- `File::open(path)` — `File: Read`.
- `File::create(path)` — `File: Write`.
- Wrap with `BufReader` / `BufWriter` for buffering.

---

## 2. `Path` and `PathBuf`

`Path` is the slice-like reference (unsized; used as `&Path`); `PathBuf` is the owned, growable form. Same relationship as `&str` / `String`, `&[T]` / `Vec<T>`.

```rust
use std::path::{Path, PathBuf};

let p: &Path = Path::new("data/input.txt");
let mut buf: PathBuf = PathBuf::from("/tmp");
buf.push("file.txt");                   // /tmp/file.txt
buf.set_extension("log");               // /tmp/file.log

p.file_name();                          // Option<&OsStr>: "input.txt"
p.parent();                             // Option<&Path>: "data"
p.extension();                          // Option<&OsStr>: "txt"
p.is_file();
p.exists();
```

A `Path` doesn't require the file to exist. It's just text representing a filesystem location.

`OsStr` / `OsString` exist because filesystem strings aren't always valid UTF-8 (Unix paths are arbitrary bytes; Windows uses UTF-16 with possibly invalid sequences). For application code, you often `.to_str()` (returns `Option<&str>` if valid UTF-8) or `.display()` for printing.

```rust
println!("{}", p.display());            // lossy display, infallible
let s: &str = p.to_str().unwrap();      // if you need UTF-8
```

---

## 3. Reading

### 3.1 Whole file

```rust
use std::fs;

let s: String = fs::read_to_string("data.txt")?;            // UTF-8 required; errors otherwise
let bytes: Vec<u8> = fs::read("data.bin")?;                  // raw
```

Don't use these on multi-GB files — they load everything into memory.

### 3.2 Streaming via `Read`

```rust
use std::fs::File;
use std::io::{BufRead, BufReader, Read};

let f = File::open("big.txt")?;
let mut reader = BufReader::new(f);

// line-by-line
for line in reader.lines() {
    let line = line?;
    process(&line);
}

// custom-chunked
let mut buf = vec![0u8; 8192];
loop {
    let n = reader.read(&mut buf)?;
    if n == 0 { break; }
    process_chunk(&buf[..n]);
}
```

`BufReader` adds an in-memory buffer, reducing system calls. Always wrap a raw `File` in `BufReader` for line-oriented reading. `lines()` returns an iterator of `Result<String, io::Error>`.

---

## 4. Writing

### 4.1 Whole file

```rust
fs::write("out.txt", "hello\n")?;       // overwrites
fs::write("out.bin", &[0u8, 1, 2])?;
```

### 4.2 Streaming via `Write`

```rust
use std::fs::File;
use std::io::{BufWriter, Write};

let f = File::create("out.txt")?;
let mut w = BufWriter::new(f);

writeln!(w, "line {}", 1)?;
writeln!(w, "line {}", 2)?;
w.flush()?;                              // important — BufWriter buffers

// or open with options:
use std::fs::OpenOptions;

let f = OpenOptions::new().create(true).append(true).open("log.txt")?;
let mut w = BufWriter::new(f);
writeln!(w, "appended")?;
```

`writeln!` is like `println!` but writes to a `Write` impl. `write!` (no newline). `BufWriter` flushes on drop, but explicit `.flush()?` lets you observe errors before drop.

`OpenOptions` patterns:
- `read(true).write(true)`
- `create(true)` — create if missing.
- `create_new(true)` — fail if exists.
- `truncate(true)` — clear before writing.
- `append(true)` — open for appending.

---

## 5. The `Read` and `Write` traits

These are foundational. Anything you can read bytes from implements `Read`; anything you can write bytes to implements `Write`. `File`, `TcpStream`, `Stdin`, `Stdout`, in-memory `Vec<u8>`, and many wrappers (`BufReader`, `gz` decoder, etc.) all share these traits.

A function that takes `impl Read` accepts any of them:
```rust
fn count_bytes<R: Read>(mut r: R) -> std::io::Result<u64> {
    let mut buf = [0u8; 8192];
    let mut total = 0u64;
    loop {
        let n = r.read(&mut buf)?;
        if n == 0 { break; }
        total += n as u64;
    }
    Ok(total)
}
```

---

## 6. Filesystem operations

```rust
use std::fs;

fs::create_dir("new_dir")?;             // create — fails if exists
fs::create_dir_all("a/b/c")?;            // create with parents

fs::remove_file("file.txt")?;
fs::remove_dir("dir")?;                  // empty only
fs::remove_dir_all("dir")?;              // recursive

fs::copy(src, dst)?;                     // copy file
fs::rename(src, dst)?;                   // move (same filesystem) / rename

fs::metadata("file.txt")?;               // size, modified time, etc.
fs::symlink_metadata("link")?;            // doesn't follow symlinks
```

### 6.1 Directory listing

```rust
for entry in fs::read_dir("dir")? {
    let entry = entry?;
    let path = entry.path();              // PathBuf
    let kind = entry.file_type()?;
    println!("{} {}", kind.is_dir(), path.display());
}
```

`read_dir` returns an iterator of `Result<DirEntry>`. The double `?` (one in the `for`, one inside) is normal — opening the iterator can fail, and each entry can fail.

For recursive walking, use the `walkdir` crate (small, popular). The standard library doesn't ship a recursive walk function.

---

## 7. Standard streams

```rust
use std::io::{self, BufRead, Write};

let stdin = io::stdin();
let stdout = io::stdout();

// read a line
let mut line = String::new();
stdin.lock().read_line(&mut line)?;

// or via BufRead
let stdin = io::stdin();
for line in stdin.lock().lines() {
    let line = line?;
    println!("got: {}", line);
}

// write
let mut out = stdout.lock();
writeln!(out, "hi")?;
```

`stdin().lock()` / `stdout().lock()` return guards — useful for performance because they avoid acquiring the lock on every operation.

`println!` and `eprintln!` (stderr) use the locking stdout/stderr internally.

---

## 8. Error handling

I/O functions return `std::io::Result<T>`, which is `Result<T, std::io::Error>`. Common patterns:

```rust
match fs::read_to_string(p) {
    Ok(s) => process(s),
    Err(e) if e.kind() == std::io::ErrorKind::NotFound => use_default(),
    Err(e) => return Err(e.into()),
}
```

`io::ErrorKind` lets you match on the failure type — `NotFound`, `PermissionDenied`, `AlreadyExists`, `WouldBlock`, etc. Most everyday code just propagates with `?`.

---

## 9. Binary I/O

For structured binary, the `byteorder` crate is standard:
```rust
use byteorder::{LittleEndian, ReadBytesExt, WriteBytesExt};

let mut f = File::open("data.bin")?;
let n = f.read_u32::<LittleEndian>()?;
let l = f.read_i64::<LittleEndian>()?;
```

For serialization, look at `bincode` (binary), `serde_json` (JSON), `toml`, `serde_yaml`, etc. (Module 26.)

---

## 10. A worked example — line counter

```rust
use std::fs::File;
use std::io::{BufRead, BufReader};
use std::path::Path;
use std::env;

fn count_lines<P: AsRef<Path>>(path: P) -> std::io::Result<usize> {
    let f = File::open(path)?;
    let r = BufReader::new(f);
    Ok(r.lines().count())
}

fn main() -> std::io::Result<()> {
    let args: Vec<_> = env::args().skip(1).collect();
    for a in args {
        match count_lines(&a) {
            Ok(n)  => println!("{}: {}", a, n),
            Err(e) => eprintln!("{}: {}", a, e),
        }
    }
    Ok(())
}
```

`AsRef<Path>` lets the function accept `&str`, `String`, `Path`, `PathBuf` — the standard way of writing path-accepting APIs.

---

## 11. Tips

- **Always wrap files in `BufReader` / `BufWriter`** for line-oriented or small-write I/O.
- **Always `flush()`** before relying on output being on disk (or trust the implicit drop, but explicit is clearer).
- **Use `tempfile`** crate for tests / temp work — it cleans up automatically.
- **`fs::read_to_string` requires UTF-8.** Use `fs::read` + manual decoding for other encodings.
- **For atomic writes**, write to a temp file then `rename` — `rename` is atomic on the same filesystem.

---

## 12. Try this

1. Implement `fn copy_file(src: &Path, dst: &Path) -> io::Result<u64>` using `BufReader`/`BufWriter` and `io::copy(&mut reader, &mut writer)`.
2. Iterate every regular file in a directory recursively (use the `walkdir` crate or hand-roll with `read_dir` + a stack).
3. Read a CSV file (no quotes, simple split) into `Vec<Vec<String>>`. Then add UTF-8 BOM handling — strip leading `\u{FEFF}` if present.
4. Why is `BufReader::new(f).lines()` better than `fs::read_to_string(...).lines()` for a 10 GB file?

---

**Next:** [Module 18 — Concurrency basics](./18-concurrency-basics.md)
