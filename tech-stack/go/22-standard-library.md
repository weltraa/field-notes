<a id='top'></a>

## Standard library

Use `go doc time` for a package overview and `go doc time.Parse` for one
declaration. The [standard library index](https://pkg.go.dev/std) lists
packages by import path. The package name can differ from the last path
component. For example, `math/rand/v2` <sup>Go 1.22</sup> declares `rand`.

### Finding a package

| Task | Packages and operations |
|---|---|
| Format values | `fmt.Printf`, `fmt.Sprintf`, `fmt.Fprintf` |
| Convert numbers | `strconv.Atoi`, `strconv.ParseInt`, `strconv.AppendInt` |
| Text and bytes | `strings.Cut`, `bytes.Buffer` |
| Unicode | `unicode.IsSpace`, `unicode/utf8` |
| Match patterns | `regexp` |
| Collections | `cmp.Compare`, `slices`, `maps`, `iter`, `container/heap` |
| Calculate | `math`, `math/bits`, `math/big`, `math/rand/v2` |
| Read configuration | `os.Args`, `flag`, `os.LookupEnv` |
| Read and write files | `os`, `io`, `io/fs`, `bufio`, `path/filepath` |
| Encode data | `encoding/csv`, `encoding/binary`, `encoding/json/v2` |
| Work with HTTP | `net/url`, `net/http`, `net/http/httptest` |
| Work with clocks | `time.Time`, `time.Duration`, `time.Timer` |
| Diagnose problems | `errors`, `log/slog`, `runtime/pprof` |
| Coordinate work | `context`, `sync`, `sync/atomic` |
| Test behavior | `testing`, `testing/fstest`, `testing/synctest` |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading command-line arguments

A `flag.FlagSet` lets a function parse a supplied slice. A command can
pass `os.Args[1:]` to skip the program name. A test can supply its own
arguments without starting a process.

```go
package main

import (
	"errors"
	"flag"
	"fmt"
	"io"
)

func label(args []string) (string, error) {
	fs := flag.NewFlagSet("label", flag.ContinueOnError)
	fs.SetOutput(io.Discard)
	id := fs.Int("id", 1, "positive ID")
	if err := fs.Parse(args); err != nil {
		return "", err
	}
	if *id < 1 || fs.NArg() != 1 {
		return "", errors.New("expected a positive ID and a name")
	}
	return fmt.Sprintf("%02d %s", *id, fs.Arg(0)), nil
}

func main() {
	for _, args := range [][]string{{"-id=3", "alpha"}, {"beta"}} {
		text, err := label(args)
		if err != nil {
			fmt.Println(err)
			return
		}
		fmt.Println(text)
		// => 03 alpha
		// => 01 beta
	}
}
```

`fs.Int` returns a pointer to the parsed value. Flag parsing stops at
the first positional argument or `--`. Here the caller reports errors,
so `io.Discard` <sup>Go 1.16</sup> suppresses the parser's output.
Keep help available for interactive commands.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a format

| Format | Meaning |
|---|---|
| `%v`, `%+v` | Default representation, optionally with struct field names |
| `%T` | Dynamic type |
| `%q` | Quoted string or character with escapes |
| `%d`, `%02d` | Decimal integer, optionally padded to at least two digits |
| `%x`, `% x` | Hexadecimal, optionally with spaces between string bytes |
| `%.2f` | Floating-point value with two digits after the decimal point |

`fmt.Sprintf` returns a string. `fmt.Fprintf` writes to an
[`io.Writer`](./15-interfaces-and-method-sets.md#asking-for-one-operation).
For structured logs, pass a message and key-value pairs to `slog.Info`
or `slog.Error` <sup>Go 1.21</sup> so consumers can filter by field.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Instants and durations

`time.Time` represents an instant. `time.Duration` counts nanoseconds.
Keep units explicit, as in `time.Duration(n) * time.Second`.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	start, err := time.Parse(time.RFC3339, "2026-05-02T23:50:00Z")
	if err != nil {
		fmt.Println(err)
		return
	}
	end := start.Add(15 * time.Minute)
	fmt.Println(end.Format("2006-01-02 15:04")) // => 2026-05-03 00:05
	fmt.Println(end.Sub(start))                 // => 15m0s
}
```

A layout shows how Go's reference time would look. Use `01` for the
month, `02` for the day and `15` for the hour on a 24-hour clock.

- Compare instants with `t.Equal(u)`. The `==` operator also compares
  location and monotonic readings.
- Use `t.AddDate(0, 0, 1)` to advance one local calendar day. Across
  a clock change the interval can differ from 24 hours.
- `time.Now()` normally captures wall and monotonic readings
  <sup>Go 1.9</sup>. `time.Since(start)` can use the monotonic reading
  to measure elapsed time across wall clock adjustments. Parsing and
  serialization do not preserve it. For short operations, use a
  [benchmark](./34-benchmarks-and-allocations.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [21. API design](./21-api-design.md) ·
[Contents](./README.md#contents) ·
[23. Files and streams](./23-files-and-streams.md) →
