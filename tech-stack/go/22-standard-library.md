<a id="readme-top"></a>

## Standard library

Before writing a helper, look for the operation in the standard
library. We can read the package overview with `go doc time`,
then narrow the search with `go doc time.Parse`.

### Finding a package

| Task | Packages and starting points |
|---|---|
| Format output or convert a number | `fmt.Printf`, `fmt.Sprintf`, `strconv.Atoi`, `strconv.ParseInt`, `strconv.AppendInt` |
| Work with [text](./11-strings-bytes-and-runes.md) or mutable bytes | `strings.Cut`, `bytes.Buffer`, `unicode.IsSpace`, `unicode/utf8`, `regexp` |
| Compare, search and sort | `cmp.Compare`, [slices](./17-iterators-and-algorithms.md), [maps](./10-maps.md), `iter`, `container/heap` |
| Calculate with numbers | `math`, `math/bits`, `math/big` for arbitrary precision, `math/rand/v2` for simulations |
| Read arguments and settings | `os.Args`, `flag`, `os.LookupEnv` |
| Read or write [files](./23-files-and-streams.md) | `os`, `io`, `io/fs`, `bufio`, `path/filepath` |
| Exchange data | `encoding/csv`, `encoding/binary`, [encoding/json/v2](./24-json-and-http.md), `net/url`, `net/http` |
| Work with clocks | `time.Time`, `time.Duration`, [time.Timer](./27-select-and-timers.md) |
| Report or investigate a problem | [errors](./18-errors-and-wrapping.md), `log/slog`, [runtime/pprof](./35-profiling-and-tracing.md) |
| Coordinate work | [context](./28-context-and-cancellation.md), [sync](./30-synchronization.md), [sync/atomic](./31-atomics-and-the-memory-model.md) |
| Check behavior | [testing](./33-testing-and-fuzzing.md), `testing/fstest`, `net/http/httptest`, `testing/synctest` |

The [standard library index](https://pkg.go.dev/std) lists
packages by import path. The final component often supplies
the name we use in code. For a versioned path such as
`math/rand/v2`, the package name is `rand`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading command-line arguments

A command takes a count and the name of a drink. We can try
its argument parser without starting a separate process.

`options.go`

```go
package main

import (
	"errors"
	"flag"
	"fmt"
	"io"
)

func order(args []string) (string, error) {
	fs := flag.NewFlagSet("order", flag.ContinueOnError)
	fs.SetOutput(io.Discard)
	cups := fs.Int("cups", 1, "number of cups")
	if err := fs.Parse(args); err != nil {
		return "", err
	}
	if *cups < 1 || fs.NArg() != 1 {
		return "", errors.New("expected a positive count and one drink")
	}
	return fmt.Sprintf("%d %s", *cups, fs.Arg(0)), nil
}

func main() {
	for _, args := range [][]string{{"-cups=3", "tea"}, {"milk"}} {
		label, err := order(args)
		if err != nil {
			fmt.Println(err)
			return
		}
		fmt.Println(label)
		// => 3 tea
		// => 1 milk
	}
}
```

In a command pass `os.Args[1:]` to `order`. The first entry
names the program. `fs.Int` returns a pointer to the parsed
value. Flag parsing stops at the first positional argument
or `--`. Here the caller handles errors, so we suppress the
parser's own output. Keep a help path for an interactive tool.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a format

| Format | For example |
|---|---|
| `%v`, `%+v` | Default representation, or include field names for a struct. |
| `%T` | Dynamic type, useful for interfaces. |
| `%q` | Quoted string or character with escapes. |
| `%d`, `%02d` | Decimal integer, optionally padded with zeros to at least two digits. |
| `%x`, `% x` | Hexadecimal digits, optionally with spaces between bytes of a string. |
| `%.2f` | Floating-point number with two digits after the decimal point. |

`fmt.Sprintf` returns a string. `fmt.Fprintf` writes to an
[io.Writer](./15-interfaces-and-method-sets.md#asking-for-one-operation). For structured logs,
pass a message and key-value pairs to `slog.Info` or `slog.Error`
so consumers can filter by fields.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Instants and durations

`pickup.go`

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
	ready := start.Add(15 * time.Minute)
	fmt.Println(ready.Format("2006-01-02 15:04")) // => 2026-05-03 00:05
	fmt.Println(ready.Sub(start))                 // => 15m0s
}
```

A layout shows how Go's **reference time** would look. Use
`01` for the month, `02` for the day and `15` for the hour on
a 24-hour clock. `time.Duration` counts nanoseconds. Express
units explicitly, as in `time.Duration(n) * time.Second`.

Use `t.Equal(u)` to compare instants. `==` also compares the
location and monotonic reading. For the same local hour tomorrow
use `t.AddDate(0, 0, 1)`. Across a clock change the interval
can differ from 24 hours.

<details>
<summary><strong>Under the hood</strong> · Which clock measures elapsed time?</summary>

`start := time.Now()` normally captures a wall clock reading
and a monotonic reading. `time.Since(start)` can use the latter
so a wall clock adjustment doesn't distort the interval. Parsed
and serialized times lack that monotonic reading. Use a
[benchmark](./34-benchmarks-and-allocations.md) for short, repeatable operations.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [21. API design](./21-api-design.md) · [Contents](./README.md#contents) · [23. Files and streams](./23-files-and-streams.md) →
