<a id='top'></a>

## Files and streams

An `io.Reader` supplies bytes and an `io.Writer` accepts them. A function
that takes a reader can process a file, a connection or an in-memory
string. The same code can run in a test without opening a file.

### Choosing how much to read

| Operation | Use |
|---|---|
| `os.ReadFile(name)` <sup>Go 1.16</sup> | Open, read and close a file. |
| `io.ReadAll(r)` <sup>Go 1.16</sup> | Read an entire stream into memory. |
| `io.ReadFull(r, buf)` | Read one fixed-size record. |
| `io.Copy(dst, src)` | Transfer bytes until EOF or another error. |
| `bufio.Scanner` <sup>Go 1.1</sup> | Read lines or other bounded tokens. |
| `bufio.Reader` | Control delimiters, lookahead and long records. |

`Read` can return both `n > 0` and an error. Process `buf[:n]` first.
A short read alone does not imply end of input. `io.EOF` signals the end.
`io.ReadFull` reports `io.ErrUnexpectedEOF` for a partial final record.
`io.Copy` returns a nil error on successful completion. Bound untrusted
input before reading it all into memory.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading one line at a time

A scanner splits input into lines by default and strips line endings.
The final line can still contain data without a trailing newline.

```go
package main

import (
	"bufio"
	"fmt"
	"io"
	"strings"
)

func count(r io.Reader) (int, error) {
	scan := bufio.NewScanner(r)
	n := 0
	for scan.Scan() {
		if len(scan.Bytes()) > 0 {
			n++
		}
	}
	return n, scan.Err()
}

func main() {
	n, err := count(strings.NewReader("one\n\ntwo"))
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(n) // => 2
}
```

`Scan` returns false at the end or on failure. Check `Err` to distinguish
them. If a token might exceed the default limit, call
`scan.Buffer(nil, maxBytes)` <sup>Go 1.6</sup> before scanning.
The loop needs space for one token at a time.

`scan.Bytes()` borrows the current token. The next `Scan` can overwrite
those bytes. To keep the data, use `bytes.Clone` <sup>Go 1.20</sup>
or save the string from `scan.Text()`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Opening and closing files

Check the error from `os.Open` before scheduling `defer f.Close()`.
The function opening a file usually owns the close. A function that
borrows a reader leaves closing to its caller.

| Function | Effect |
|---|---|
| `filepath.Join(dir, name)` | Join components using the host's conventions. |
| `os.Create(name)` | Create a file or truncate an existing one. |
| `os.OpenFile(name, flags, mode)` | Choose access and creation behavior. |
| `os.CreateTemp(dir, "data-*")` <sup>Go 1.16</sup> | Create a unique file. |

Use `path` for slash-separated paths. To create a file only if the name
is unused, pass `os.O_WRONLY|os.O_CREATE|os.O_EXCL` and mode `0o600` to
`os.OpenFile`. The caller is responsible for removing temporary files.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Writing and flushing

A buffered write may succeed while data remains in memory. Check
`Flush` and close the file even if flushing fails.

```go
package main

import (
	"bufio"
	"errors"
	"fmt"
	"os"
)

func save(f *os.File) (err error) {
	defer func() { err = errors.Join(err, f.Close()) }()
	w := bufio.NewWriter(f)
	for _, line := range []string{"one", "two"} {
		if _, err := fmt.Fprintln(w, line); err != nil {
			return err
		}
	}
	return w.Flush()
}

func main() {
	f, err := os.CreateTemp("", "data-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.Remove(f.Name())
	if err := save(f); err != nil {
		fmt.Println(err)
		return
	}
	data, err := os.ReadFile(f.Name())
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Printf("%q\n", data) // => "one\ntwo\n"
}
```

`save` takes responsibility for closing the file. Its deferred closure
[keeps both errors](./18-errors-and-wrapping.md#keeping-more-than-one-failure)
if necessary. Buffering combines small writes at the cost of memory and
delayed delivery. `Flush` sends data to the underlying writer. To request
durable storage, check `f.Sync()` after flushing and before closing.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [22. Standard library](./22-standard-library.md) ·
[Contents](./README.md#contents) ·
[24. JSON and HTTP](./24-json-and-http.md) →
