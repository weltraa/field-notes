<a id="readme-top"></a>

## Benchmarks and allocations

A receipt lists all the drinks on one line. We can build
it a piece at a time or give the whole list to `strings.Join`.
Both versions produce the same text. How much work does each
version do as the order grows?

### Checking the result first

Create a separate directory for this example. We'll use the
same module for [profiling](./35-profiling-and-tracing.md).

```sh
mkdir labels
cd labels
go mod init example.com/labels
```

Save the following file as `labels_test.go`. A test checks the
output before we compare the costs.

`labels_test.go`

```go
package labels

import (
	"strings"
	"testing"
)

func loop(items []string) string {
	var s string
	for i, item := range items {
		if i > 0 {
			s += ", "
		}
		s += item
	}
	return s
}

func join(items []string) string {
	return strings.Join(items, ", ")
}

func TestLabels(t *testing.T) {
	for _, tt := range []struct {
		items []string
		want  string
	}{
		{nil, ""},
		{[]string{"tea"}, "tea"},
		{[]string{"tea", "milk"}, "tea, milk"},
	} {
		a, b := loop(tt.items), join(tt.items)
		if a != tt.want || b != tt.want {
			t.Errorf("items %q: loop = %q, join = %q, want %q", tt.items, a, b, tt.want)
		}
	}
}

func BenchmarkLabels(b *testing.B) {
	items := make([]string, 128)
	for i := range items {
		items[i] = "tea"
	}
	b.Run("loop", func(b *testing.B) {
		for b.Loop() {
			loop(items)
		}
	})
	b.Run("join", func(b *testing.B) {
		for b.Loop() {
			join(items)
		}
	})
}

// go test => PASS
```

`TestLabels` includes the empty input and the single item
that needs no separator. In the benchmark both implementations
read the same 128 strings without changing them. For a function
that sorts in place, prepare fresh unsorted data for each run
or we'll end up measuring an already sorted input.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Timing the operation

```sh
go test
go test -run '^$' -bench '^BenchmarkLabels$' -benchmem -count=5
```

- `-run '^$'` skips the ordinary tests. `-bench` selects
  benchmarks by name. `-count=5` gives us repeated measurements.
- `b.Loop()` controls how many iterations to run and times the
  loop body. Setup before the first call and cleanup after the
  last one stay outside the timing.
- Use the exact form `for b.Loop()`. Go keeps call arguments
  and results in the body alive to help prevent the compiler
  from removing the operation. Don't add another loop over `b.N`.
- `-benchmem` asks for allocation statistics. Use
  `b.ReportAllocs()` to request them in one benchmark.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading the columns

| Column | Meaning |
|---|---|
| Benchmark name | Benchmark, sub-benchmark and a suffix for `GOMAXPROCS` when greater than one. |
| Iterations | How many times we ran the operation. A faster operation often gets more iterations. |
| `ns/op` | Average elapsed nanoseconds per operation. |
| `B/op` | Average bytes allocated on the Go heap per operation. |
| `allocs/op` | Average number of Go heap allocations per operation. |

A small fractional cost can round down to zero in the output.
These columns don't measure memory still live at the end.
For an isolated allocation count, `testing.AllocsPerRun`
warms up the function and measures repeated calls with
`GOMAXPROCS` temporarily set to one.

<details>
<summary><strong>Under the hood</strong> · Why can the same receipt require so many more bytes?</summary>

128 copies of `"tea"` and 127 separators give us just
`128 × 3 + 127 × 2 = 638` bytes of output. The loop repeatedly
builds a new string containing the old prefix. With equal-size
pieces the bytes copied grow like `1 + 2 + ... + n`, or O(n²).

The standard implementation of `strings.Join` works out the
length first and can reserve space before filling it. It scans
the list and writes the output in linear time. Allocator size
classes can make `B/op` a little larger than the final length.
On Linux/amd64 with Go 1.27.5, the five runs above gave us
the following allocation counts for one 638-byte label.

| Implementation | `B/op` | `allocs/op` |
|---|---:|---:|
| `loop` | 85,576 | 254 |
| `join` | 640 | 1 |

These are measurements of this input and build. Compare the
pattern on your machine. Exact counts can change with the
compiler and allocator.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparing two runs

Keep the Go version, machine, input distribution, CPU settings
and build flags fixed. Measure several input sizes, including
the common small case. A difference smaller than the variation
between runs needs more evidence.

Use `b.RunParallel` for a separate experiment with concurrent
callers. Include the cost of synchronization when it's part
of the operation. Measure throughput separately from an
individual caller's latency. Run correctness checks with
`-race` and measure performance with a normal build.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [33. Testing and fuzzing](./33-testing-and-fuzzing.md) · [Contents](./README.md#contents) · [35. Profiling and tracing](./35-profiling-and-tracing.md) →
