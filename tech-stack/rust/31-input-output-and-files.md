<a id="readme-top"></a>

## Input, output and files

A report can read orders from a file, a pipe or a few bytes in
a test. Let the calculation ask for the operations it needs.
Choose where the bytes come from at the edge of the program.

### Choosing a stream

| Trait from `std::io` | Useful operations |
|---|---|
| `Read` | `read`, `read_to_end`, `read_exact` for a fixed-size field |
| `BufRead` | `read_line`, `lines` and `split` on buffered input |
| `Write` | `write_all`, `write!`, `writeln!` and `flush` |
| `Seek` | `seek` and `rewind` when the position can change |

A successful `read` or `write` can transfer fewer bytes than
requested. Use `read_exact` or `write_all` when we need the whole
buffer. A short file gives `UnexpectedEof` on `read_exact`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading line by line

`report.rs`

```rust
use std::io::{self, BufRead, Write};

fn report(mut input: impl BufRead, mut out: impl Write) -> io::Result<()> {
    let mut line = String::new();
    let mut count = 0_u64;
    loop {
        line.clear();
        if input.read_line(&mut line)? == 0 {
            break;
        }
        if !line.trim().is_empty() {
            count = count
                .checked_add(1)
                .ok_or_else(|| io::Error::other("too many orders"))?;
        }
    }
    writeln!(out, "{count} orders")?;
    out.flush()
}

fn main() -> io::Result<()> {
    let orders = b"tea\n\nmint";
    report(&orders[..], io::stdout().lock())?; // => 2 orders
    Ok(())
}
```

`read_line` appends to the string and keeps the newline if
present. A blank line consumes a byte. A return count of zero
means end of input here. Clearing the string keeps its allocation
for the next line. The final line needs no newline.

Use `io::stdin().lock()` for terminal input or `BufReader::new(file)`
for a file. `lines()` is convenient when we want a fresh `String`
for each line. Check each `io::Result`. Skipping read errors can
produce a plausible but incomplete report.

<details>
<summary><strong>Under the hood</strong> · How much memory does streaming save?</summary>

Reading a whole file needs space proportional to its length.
This loop keeps a buffer large enough for the longest line seen
plus the reader's own buffer. A single unbounded line can still
exhaust memory. Apply a byte limit and reject oversize records
when the source is untrusted.

A `BufWriter` can combine small writes. Explicit `flush` reports
failures that dropping the writer could hide. Persistent storage
may also need a file synchronization operation.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Working with files

Save this example under its filename and run it from the same
directory. It reads its own source when we omit the argument.

`source.rs`

```rust
use std::env;
use std::fs;
use std::io;
use std::path::PathBuf;

fn main() -> io::Result<()> {
    let path = env::args_os()
        .nth(1)
        .map(PathBuf::from)
        .unwrap_or_else(|| PathBuf::from("source.rs"));
    let text = fs::read_to_string(path)?;
    println!("{}", text.contains("fn main()")); // => true
    Ok(())
}
```

`args_os` preserves non-Unicode arguments. Position zero usually
holds the program name. `PathBuf` owns a path and `&Path` borrows
one. Use `dir.join("orders.txt")` for a child path.

| Operation | When to use it |
|---|---|
| `fs::read(path)` | Read a whole file as bytes. |
| `fs::read_to_string(path)` | Require valid UTF-8. |
| `File::open(path)` | Read incrementally or seek. |
| `File::create(path)` | Create or **truncate** an existing file. |
| `File::create_new(path)` | Fail atomically if the path already exists. |
| `OpenOptions::new().create(true).append(true).open(path)` | Add data at the end. |

Handle the result of opening the file directly. A prior existence
check can become stale before the open.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Formatting a line

| Expression | Use |
|---|---|
| `println!("{price:.2}")` | Write a floating-point value with two decimal places to standard output. |
| `eprintln!("{error}")` | Keep diagnostics on standard error. |
| `format!("{id:04}")` | Build an owned string with zero padding. |
| `writeln!(out, "{name}")?` | Propagate a write error to the caller. |

Import `std::io::Write` for byte streams and `std::fmt::Write`
for [building a string](./14-strings-and-utf-8.md#building-a-string). When both traits
are needed, import one with `as _` to avoid a name collision.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [30. Dependencies, features and workspaces](./30-dependencies-features-and-workspaces.md) · [Contents](./README.md#contents) · [32. Testing and documentation](./32-testing-and-documentation.md) →
