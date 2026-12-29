<a id="readme-top"></a>

## Profiling and tracing

A [benchmark](./34-benchmarks-and-allocations.md) tells us the cost of one operation. A
**profile** helps us find the functions responsible. A
**trace** lets us follow work and waiting over time. Pick
the question before collecting data.

### Finding expensive calls

Start in the `labels` directory with
[labels_test.go](./34-benchmarks-and-allocations.md#checking-the-result-first).
Collect a CPU profile for just the version that repeatedly
concatenates strings.

```sh
go test -run '^$' -bench '^BenchmarkLabels$/^loop$' -benchtime=2s -cpuprofile=cpu.out
go tool pprof -top cpu.out
go tool pprof -top -cum cpu.out
go tool pprof -list='labels.loop' cpu.out
```

Keep the generated `labels.test` binary with its matching
profiles. `go tool pprof cpu.out` also accepts interactive
commands such as `top`, `list` and `quit`.

| Column | What it tells us |
|---|---|
| `flat` | Samples attributed to the function itself. |
| `cum` | Samples that include the function on the call path, including work in callees. |
| `flat%`, `cum%` | The corresponding share of the sample total. |

If copying or allocation dominates the flat view, follow the
cumulative view back to our loop. A line that calls a costly
helper can have a small flat count. CPU profiles sample running
code. A slow request that spends its time waiting may barely
appear.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Allocated and retained bytes

Collect memory data on its own. Repeat with `join` in place
of `loop` and a different output name to compare call paths.

```sh
go test -run '^$' -bench '^BenchmarkLabels$/^loop$' -benchtime=1000x -memprofile=mem.out
go tool pprof -top -alloc_space mem.out
go tool pprof -top -inuse_space mem.out
```

| Sample type | Question |
|---|---|
| `alloc_space` | Which allocation sites produced the most bytes over the run? |
| `alloc_objects` | Which sites produced the most objects? |
| `inuse_space` | Where were the bytes still live at the sampled collection allocated? |
| `inuse_objects` | How many of those objects remained live? |

Use the same number of operations for a comparison of totals.
Memory profiles sample allocations, including work outside
the timed loop. For a small experiment, `-memprofilerate=1`
records every allocation at considerable cost. Keep those
timings separate from the benchmark.

<details>
<summary><strong>Under the hood</strong> · How can a hot allocation site vanish from the live heap?</summary>

Each longer label makes the previous prefix unnecessary. The
collector can reclaim those strings. They still contributed to
`alloc_space` and [GC work](./32-stack-heap-and-garbage-collection.md). A short slice into a large
array can show the opposite pattern. The allocation appears at
the site that built the array, even if a later cache entry is
what keeps it alive.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Following a waiting goroutine

Save a second file next to `labels_test.go`. This small test
repeatedly hands a label to another goroutine.

`delivery_test.go`

```go
package labels

import "testing"

func TestDelivery(t *testing.T) {
	const orders = 1000
	out := make(chan string)
	go func() {
		defer close(out)
		for range orders {
			out <- "tea"
		}
	}()
	n := 0
	for range out {
		n++
	}
	if n != orders {
		t.Fatalf("received %d orders, want %d", n, orders)
	}
}

// go test -run TestDelivery => PASS
```

```sh
go test -o delivery.test -run '^TestDelivery$' -trace=trace.out
go tool trace -pprof=sync trace.out > sync.out
go tool pprof -top delivery.test sync.out
```

`go tool trace trace.out` opens a timeline in a browser.
Look for goroutines that are running, ready to run or waiting.
Change the channel to `make(chan string, 16)` and capture a
second trace. Both versions must deliver 1000 orders. Compare
how often the sender waits and [what buffering costs](./26-channels.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing another profile

| Symptom | Tool |
|---|---|
| Time waiting at channel operations or locks | `go test -blockprofile=block.out` to find waiting sites. |
| Many callers waiting for the same mutex | `go test -mutexprofile=mutex.out` to find the holder's critical section, typically at unlock. |
| Growing numbers of goroutines | `pprof.Lookup("goroutine")` in `runtime/pprof` to inspect current stacks. |
| A worker that can never wake up | `pprof.Lookup("goroutineleak")` for [detectable leaks](https://go.dev/doc/go1.27). |

The leak profile uses reachability to find certain permanently
blocked goroutines. A channel still reachable from a running
goroutine can hide a leak. Review [exit paths](./29-concurrent-pipelines.md#stopping-partway-through)
as well.

Collect one diagnostic at a time on representative work. Change
one thing, repeat the correctness tests, then rerun the original
benchmark without profiling. A useful change should improve the
cost we set out to reduce.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [34. Benchmarks and allocations](./34-benchmarks-and-allocations.md) · [Contents](./README.md#contents)
