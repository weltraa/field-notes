<a id="readme-top"></a>

## Testing and fuzzing

A **test** checks a result automatically. We'll check the
[packing package](./20-packages-and-modules.md#packages-and-imports) from the outside,
just as a client would. Save the next three files alongside
`packing/packing.go` in the `shop` module.

### Checking several cases

`packing/boxes_test.go`

```go
package packing_test

import (
	"testing"

	"example.com/shop/packing"
)

func TestBoxes(t *testing.T) {
	tests := []struct {
		name string
		cups int
		want int
	}{
		{"negative", -1, 0},
		{"empty", 0, 0},
		{"one", 1, 1},
		{"exact", 6, 1},
		{"extra", 7, 2},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if got := packing.Boxes(tt.cups); got != tt.want {
				t.Errorf("Boxes(%d) = %d, want %d", tt.cups, got, tt.want)
			}
		})
	}
}

// go test ./packing => ok
```

`go test` includes files ending in `_test.go`. The package
`packing_test` can only use exported names. Use `package packing`
for tests that need package-private details.

| Tool | Use |
|---|---|
| `t.Errorf` | Report a failure and continue checking. Include the input, actual and expected values. |
| `t.Fatalf` | Stop this test when later checks need the failed step. Call it from the test goroutine. |
| `t.Helper()` | Point a helper's failures at its caller. |
| `t.TempDir()` and `t.Cleanup(f)` | Get a temporary directory and register cleanup after the test and its subtests. |
| `t.Parallel()` | Allow independent tests to overlap. Avoid shared mutable state and process-wide changes. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Executable examples

`packing/example_test.go`

```go
package packing_test

import (
	"fmt"

	"example.com/shop/packing"
)

func ExampleBoxes() {
	fmt.Println(packing.Boxes(13))
	// Output: 3
}
```

`go test` runs the example and compares standard output with
the special `Output:` comment. The name connects it to `Boxes`
in the package documentation. An example without an output
comment is compiled but skipped at run time.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a property

Instead of listing every order size, describe a rule that must
hold even near the largest possible integer.

`packing/fuzz_test.go`

```go
package packing_test

import (
	"math"
	"testing"

	"example.com/shop/packing"
)

func FuzzBoxes(f *testing.F) {
	for _, n := range []int{-1, 0, 6, 7, math.MaxInt} {
		f.Add(n)
	}
	f.Fuzz(func(t *testing.T, n int) {
		want := 0
		if n > 0 {
			want = n / 6
			if n%6 != 0 {
				want++
			}
		}
		if got := packing.Boxes(n); got != want {
			t.Fatalf("Boxes(%d) = %d, want %d", n, got, want)
		}
	})
}

// go test ./packing => ok
```

The test computes full boxes and a remainder independently of
the implementation. Adding five before division would overflow
at `math.MaxInt`. Keep the target deterministic and avoid state
shared between runs.

From `shop`, run the seeds with ordinary tests or ask the fuzzer
to generate new inputs. Keep a failing input as a regression
case in `testdata/fuzz`.

```sh
go test ./...
go test -run '^TestBoxes$/^exact$' -v ./packing
go test -cover ./packing
go test -fuzz '^FuzzBoxes$' -fuzztime=5s ./packing
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Testing a deadline

This file stands alone. Save it in a separate directory and
run `go test -race timeout_test.go`.

`timeout_test.go`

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

// go test -race timeout_test.go => ok
```

`testing/synctest` runs the function and its goroutines with
a fake clock. Time advances when all the goroutines in the
group are durably blocked, so this test doesn't take an hour.
Use `synctest.Wait()` to wait until the other goroutines in the
group finish or block in that way. Keep real network I/O outside
these tests.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Looking for races

Run `go vet ./...` for suspicious code and `go test -race ./...`
on a [supported platform](https://go.dev/doc/articles/race_detector).
Use `-count=10` to repeat tests and `-shuffle=on` to vary their
order. A race report gives both access stacks and the creation
sites of the goroutines involved.

The detector instruments executed paths and costs time and
memory. A clean run can't prove all paths race-free. Coverage
measures which statements ran. A test still needs to check the
result, including failure paths and [ordering](./31-atomics-and-the-memory-model.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [32. Stack, heap and garbage collection](./32-stack-heap-and-garbage-collection.md) · [Contents](./README.md#contents) · [34. Benchmarks and allocations](./34-benchmarks-and-allocations.md) →
