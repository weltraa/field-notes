<a id="readme-top"></a>

## Files and streams

A file, a network connection and a string in memory can all
supply bytes. A function that takes an `io.Reader` can work
with any of them. We can test the calculation without creating
a file.

### Choosing how much to read

| Operation | When to use it |
|---|---|
| `os.ReadFile(name)` | A small file we want in one byte slice. The function opens and closes it. |
| `io.ReadAll(r)` | A stream whose entire contents fit in memory. Bound untrusted input first. |
| `io.ReadFull(r, buf)` | A fixed-size record. A partial record at the end gives `io.ErrUnexpectedEOF`. |
| `io.Copy(dst, src)` | Transfer bytes to a writer until EOF or another error. |
| `bufio.Scanner` | A sequence of lines or other bounded tokens. |
| `bufio.Reader` | We need control over delimiters, lookahead or long records. |

`r.Read(buf)` can return both `n > 0` and an error. Process
`buf[:n]` **first**, then handle the error. A short read alone
doesn't mean we've reached the end. `io.EOF` signals normal
end of input. `io.Copy` reports a successful transfer with a
nil error.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading one line at a time

`lines.go`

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
	n, err := count(strings.NewReader("tea\n\nmilk"))
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(n) // => 2
}
```

The default split removes line endings. The last line still
counts without a trailing newline. `Scan` returns false both
at the end and on failure. Always check `Err`. Set a suitable
maximum with `scan.Buffer(nil, maxBytes)` before the first
scan if lines can exceed the default buffer limit.

<details>
<summary><strong>Under the hood</strong> · Can we save the bytes for later?</summary>

`scan.Bytes()` borrows the current token. The next call to
`Scan` may overwrite those bytes. Consume them now, use
`bytes.Clone` or keep the string returned by `scan.Text()`.
Counting takes one pass and needs a buffer for a token, even
when the file is much larger.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Opening and closing files

`os.Open` returns a file and an error. Check the error before
scheduling `defer f.Close()`. When a function opens a file it
usually owns the close. A function such as `count` borrows its
reader and leaves closing to the caller.

| Function | Effect |
|---|---|
| `filepath.Join(dir, name)` | Build a path using the host's conventions. Use `path` for slash-separated paths. |
| `os.Create(name)` | Create a writable file or truncate an existing file. |
| `os.OpenFile(name, os.O_WRONLY\|os.O_CREATE\|os.O_EXCL, 0o600)` | Fail if the name already exists. |
| `os.CreateTemp(dir, "orders-*")` | Open a new file with a unique name. The caller removes it. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing and flushing

A successful buffered write can mean the data is still in
memory. Check `Flush` and close the file even if flushing fails.

`write.go`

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
	for _, item := range []string{"tea", "milk"} {
		if _, err := fmt.Fprintln(w, item); err != nil {
			return err
		}
	}
	return w.Flush()
}

func main() {
	f, err := os.CreateTemp("", "orders-*")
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
	fmt.Printf("%q\n", data) // => "tea\nmilk\n"
}
```

Here `save` takes responsibility for closing `f`. Its deferred
closure [keeps both errors](./18-errors-and-wrapping.md#keeping-more-than-one-failure)
if necessary. Buffering groups small writes into fewer calls
at the cost of space and delayed delivery. `Flush` sends data
to the underlying writer. To request durable file storage,
check `f.Sync()` after flushing and before closing.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [22. Standard library](./22-standard-library.md) · [Contents](./README.md#contents) · [24. JSON and HTTP](./24-json-and-http.md) →
