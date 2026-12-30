<a id='top'></a>

## Testing and fuzzing

A test checks a result automatically. Save the first three files beside
`pages/pages.go` in the [`report` module][module]. The external package
`pages_test` uses the same exported API as a client. Use `package pages`
to test package-private details.

[module]: ./20-packages-and-modules.md#packages-and-imports

### Checking several cases

Group related inputs in a table. Give each subtest <sup>Go 1.7</sup> a
name so a single case can be selected with `go test -run`.

**`pages/count_test.go`**

```go
package pages_test

import (
	"testing"

	"example.com/report/pages"
)

func TestCount(t *testing.T) {
	tests := []struct {
		name  string
		lines int
		want  int
	}{
		{"negative", -1, 0},
		{"empty", 0, 0},
		{"one", 1, 1},
		{"exact", 10, 1},
		{"extra", 11, 2},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			n := tc.lines
			if got := pages.Count(n); got != tc.want {
				t.Errorf("Count(%d) = %d, want %d",
					n, got, tc.want)
			}
		})
	}
}
```

| Method | Effect |
|---|---|
| `t.Errorf` | Report a failure and continue checking. |
| `t.Fatalf` | Stop the current test. Call from its test goroutine. |
| `t.Helper()` <sup>Go 1.9</sup> | Attribute a helper's failure to its caller. |
| `t.Cleanup(f)` <sup>Go 1.14</sup> | Run `f` after the test and subtests. |
| `t.TempDir()` <sup>Go 1.15</sup> | Return a temporary directory. |
| `t.Parallel()` | Allow independent tests to overlap. |

A temporary directory is removed automatically. Parallel tests should
avoid shared mutable state and process-wide changes.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Executable examples

`go test` includes files ending in `_test.go`. The name `ExampleCount`
associates this example with `Count` in the package documentation.

**`pages/example_test.go`**

```go
package pages_test

import (
	"fmt"

	"example.com/report/pages"
)

func ExampleCount() {
	fmt.Println(pages.Count(23))
	// Output: 3
}
```

Go compares standard output with the `Output:` comment. Without that
comment, `go test` compiles the example and skips its execution.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking a property

**Fuzzing** <sup>Go 1.18</sup> generates inputs from a seed corpus.
Check a property independently of the implementation. Here, complete
pages and a possible remainder give the expected result without adding
nine to an input that could already be `math.MaxInt`.

**`pages/fuzz_test.go`**

```go
package pages_test

import (
	"math"
	"testing"

	"example.com/report/pages"
)

func FuzzCount(f *testing.F) {
	for _, n := range []int{-1, 0, 10, 11, math.MaxInt} {
		f.Add(n)
	}
	f.Fuzz(func(t *testing.T, n int) {
		want := 0
		if n > 0 {
			want = n / 10
			if n%10 != 0 {
				want++
			}
		}
		if got := pages.Count(n); got != want {
			t.Fatalf("Count(%d) = %d, want %d", n, got, want)
		}
	})
}
```

Run these commands from `report`. Ordinary tests run the seeds.
The last command generates new inputs for five seconds.

```sh
go test ./...
go test -run '^TestCount$/^exact$' -v ./pages
go test -cover ./pages
go test -fuzz '^FuzzCount$' -fuzztime=5s ./pages
```

Keep the target deterministic and independent across runs. Retain
failing inputs in `testdata/fuzz` as regression cases.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Testing a deadline

`testing/synctest` <sup>Go 1.25</sup> runs a function and its goroutines
with a virtual clock. Save this standalone test in a separate directory
and run `go test -race timeout_test.go`.

**`timeout_test.go`**

```go
package timeout

import (
	"context"
	"errors"
	"testing"
	"testing/synctest"
	"time"
)

func TestDeadline(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		ctx, cancel := context.WithTimeout(t.Context(), time.Hour)
		defer cancel()
		if err := ctx.Err(); err != nil {
			t.Fatalf("before deadline: %v", err)
		}
		<-ctx.Done()
		if !errors.Is(ctx.Err(), context.DeadlineExceeded) {
			t.Fatalf("after deadline: %v", ctx.Err())
		}
	})
}
```

Time advances when all goroutines in the group are durably blocked,
so the test need not wait an actual hour. `synctest.Wait()` waits until
the other goroutines have finished or blocked in that way. Keep real
network I/O outside the test.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Looking for races

Use `go vet ./...` for suspicious code and `go test -race ./...` on a
[supported platform](https://go.dev/doc/articles/race_detector).
Add `-count=10` to repeat tests or `-shuffle=on` to vary their order.

A report shows the conflicting accesses and where their goroutines
started. Instrumentation costs time and memory and only checks executed
paths. Coverage measures which statements ran. Tests still need to
verify results, failures and [ordering](./31-atomics-and-the-memory-model.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [32. Stack, heap and garbage collection][previous] ·
[Contents](./README.md#contents) ·
[34. Benchmarks and allocations](./34-benchmarks-and-allocations.md) →

[previous]: ./32-stack-heap-and-garbage-collection.md
