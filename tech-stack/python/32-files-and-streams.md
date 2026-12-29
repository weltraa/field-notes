<a id="readme-top"></a>

## Files and streams

A **path** tells us where a file is. A **stream** lets us read
or write data at a current position. Use a path for a whole small
file and a stream when we want to process it a piece at a time.

### Paths and modes

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / "orders.txt"
    path.write_text("tea\nmilk\n", encoding="utf-8")
    print(path.stem, path.suffix)  # => orders .txt
    print(path.read_text(encoding="utf-8").splitlines())  # => ['tea', 'milk']
```

The `/` operator joins path components. Relative paths start in
the current working directory. For a file next to a script, start
from `Path(__file__).resolve().parent`. The temporary directory
and its contents disappear on leaving the block.

| Mode | What happens when we open the file? |
|---|---|
| `"r"` | Read an existing file. Missing files raise `FileNotFoundError`. |
| `"w"` | Create or immediately truncate a file. `write_text` also replaces the contents. |
| `"x"` | Create a new file. An existing one raises `FileExistsError`. |
| `"a"` | Append to the end, creating the file if needed. |
| `"r+"` | Open an existing file for reading and writing without truncation. |
| `"rb"`, `"wb"` | Read or write bytes. Omit `encoding`. |

Use `"x"` to avoid a separate existence check followed by an open.
The file could change between the two operations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Processing lines

```python
from io import StringIO


def total(source):
    return sum(int(line) for line in source if line.strip())


with StringIO("250\n\n50\n") as orders:
    print(total(orders))  # => 300
    print(repr(orders.readline()))  # => ''
```

For a real file, call `total` inside
`with path.open(encoding="utf-8") as orders:`. The caller owns
the stream and decides when to close it. Iterating over lines
avoids a list of the whole file. A single long line can still
take substantial memory. A blank line usually reads as `"\n"`.
An empty string from `readline()` signals end of file.

<details>
<summary><strong>Under the hood</strong> · Where do the bytes turn into strings?</summary>

A typical **CPython** text file wraps a raw file in a binary buffer
and a `TextIOWrapper`. Buffering can satisfy several small reads
from one system read. The wrapper decodes text and normally
translates `\r`, `\r\n` and `\n` into `\n` while reading.
Python's UTF-8 mode is [on by default](https://peps.python.org/pep-0686/).
An explicit encoding documents the format even if that mode is off.

`flush` moves pending output through Python's buffers. It doesn't
guarantee durable storage. For a real file, `os.fsync` after a
flush requests a system-level sync.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Standard streams

`input()` reads a line of text and strips the trailing newline.
End of input raises `EOFError`. Use `for line in sys.stdin` for
a stream of orders. A loop can also read a redirected file or the
output of another command.

```python
from io import StringIO


def receipt(source, output):
    for number, line in enumerate(source, 1):
        print(number, line.strip(), sep=". ", file=output)


with StringIO("tea\nmilk\n") as source, StringIO() as output:
    receipt(source, output)
    print(output.getvalue(), end="")
    # => 1. tea
    # => 2. milk
```

To run it on the terminal, import `sys` and call
`receipt(sys.stdin, sys.stdout)`. `sep` goes between arguments and
`end` follows the last one. Send diagnostics to `sys.stderr` so
another program can read the receipt from standard output.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading in chunks

```python
from io import BytesIO

with BytesIO(b"tea\nmilk") as source:
    sizes = []
    while chunk := source.read(3):
        sizes.append(len(chunk))
    print(sizes, source.tell())  # => [3, 3, 2] 8
    source.seek(0)
    print(source.read(3))  # => b'tea'
```

A blocking binary file returns `b""` at end of file for a
positive read size. Each `read` can allocate a new bytes object.
Use `readinto` with a reusable `bytearray` when allocation matters.
Only the returned number of bytes is fresh. A [view](./9-binary-data.md#copies-and-views)
into that buffer will see later writes.

`tell` reports a byte position here. On a text stream, treat its
result as an opaque position to pass back to `seek`. Arbitrary
byte offsets can land inside a multibyte character. Some streams,
including pipes, can't seek.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [31. Standard library](./31-standard-library.md) · [Contents](./README.md#contents) · [33. Serialization](./33-serialization.md) →
