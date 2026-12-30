<a id='top'></a>

## Benchmarks and allocations

A benchmark measures the cost of a repeatable operation. Compare two
functions that produce the same result and separate setup from the work
being measured.

### Checking the result first

Create a separate module. Keep it for the [profiles and trace][profiles]
in the next chapter.

[profiles]: ./35-profiling-and-tracing.md

```sh
mkdir labels
cd labels
go mod init example.com/labels
```

**`labels_test.go`**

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
	for _, tc := range []struct {
		items []string
		want  string
	}{
		{nil, ""},
		{[]string{"a"}, "a"},
		{[]string{"a", "b"}, "a, b"},
	} {
		a, b := loop(tc.items), join(tc.items)
		if a != tc.want || b != tc.want {
			t.Errorf("%q: got %q and %q, want %q",
				tc.items, a, b, tc.want)
		}
	}
}

func BenchmarkLabels(b *testing.B) {
	items := make([]string, 128)
	for i := range items {
		items[i] = "abc"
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
```

The test checks empty input, one item and the separator between two
items. Both benchmarks read the same 128 strings. For operations that
modify input, such as an in-place sort, restore fresh input before
each iteration or later iterations will measure a different task.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Timing the operation

```sh
go test
go test -run '^$' -bench '^BenchmarkLabels$' -benchmem -count=5
```

- `-run '^$'` skips ordinary tests. `-bench` selects benchmarks by name.
  `-count=5` repeats each measurement five times.
- `b.Loop()` <sup>Go 1.24</sup> controls the iteration count and timing.
  Setup before its first call and cleanup after its last call are excluded.
- Use the exact form `for b.Loop()`. The compiler keeps call arguments
  and results alive in the body to help prevent elimination of the work.
  Omit any additional loop over `b.N`.
- `-benchmem` requests allocation statistics. Use `b.ReportAllocs()`
  to enable them for a single benchmark.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading the columns

| Column | Meaning |
|---|---|
| Name | Benchmark, sub-benchmark and `GOMAXPROCS` suffix when above one |
| Iterations | Number of operations measured |
| `ns/op` | Mean elapsed nanoseconds per operation |
| `B/op` | Mean bytes allocated on the Go heap per operation |
| `allocs/op` | Mean number of Go heap allocations per operation |

The final string contains `128 × 3 + 127 × 2 = 638` bytes. Repeated
concatenation copies progressively longer prefixes. For equal-sized
pieces the total copying grows as O(n²). The standard implementation of
`strings.Join` computes the length first and fills the result in linear
time. The allocator can round a request up to a larger size class.

All five measurements with Go 1.27.5 on Linux/amd64 gave these counts
for the same 638-byte result. Exact counts can vary by build and input.

| Implementation | `B/op` | `allocs/op` |
|---|---:|---:|
| `loop` | 85,576 | 254 |
| `join` | 640 | 1 |

Small averages can round down to zero. For an isolated measurement,
`testing.AllocsPerRun` <sup>Go 1.1</sup> warms up the function and runs it
repeatedly with `GOMAXPROCS` temporarily set to one. Use a
[heap profile][heap] to investigate what stays live.

[heap]: ./35-profiling-and-tracing.md#allocated-and-retained-bytes

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparing two runs

Hold the Go version, machine, input distribution, CPU settings and build
flags constant. Measure several input sizes, including the common small
case. Check whether the difference exceeds normal run-to-run variation.

Use `b.RunParallel` <sup>Go 1.3</sup> for concurrent callers. Include
synchronization when it belongs to the operation. Measure throughput
separately from the latency of a single call. Run correctness checks
with `-race` and measure performance with an uninstrumented build.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [33. Testing and fuzzing](./33-testing-and-fuzzing.md) ·
[Contents](./README.md#contents) ·
[35. Profiling and tracing](./35-profiling-and-tracing.md) →
