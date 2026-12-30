<a id='top'></a>

## Profiling and tracing

A [benchmark](./34-benchmarks-and-allocations.md) measures the cost of
an operation. A **profile** attributes work to functions. A **trace**
records events over time so you can follow execution and waiting.

### Finding expensive calls

Start in the `labels` directory with [`labels_test.go`][labels].
Collect a CPU profile for the repeated concatenation benchmark.

[labels]: ./34-benchmarks-and-allocations.md#checking-the-result-first

```sh
go test -run '^$' -bench '^BenchmarkLabels$/^loop$' \
    -benchtime=2s -cpuprofile=cpu.out
go tool pprof -top cpu.out
go tool pprof -top -cum cpu.out
go tool pprof -list='labels.loop' cpu.out
```

Keep the generated `labels.test` binary with the matching profiles.
Use `go tool pprof cpu.out` for interactive commands such as `top`,
`list` and `quit`.

| Column | Meaning |
|---|---|
| `flat` | Samples attributed to the function itself |
| `cum` | Samples that include the function anywhere on the call path |
| `flat%`, `cum%` | Corresponding shares of the total |

If copying dominates the flat view, use cumulative samples to find its
callers. An expensive call can contribute little flat time to the calling
line. CPU samples cover running code. A request spent mostly waiting may
barely appear.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Allocated and retained bytes

Collect memory data separately. Repeat with `join` in place of `loop`
and a different output file to compare the same number of operations.

```sh
go test -run '^$' -bench '^BenchmarkLabels$/^loop$' \
    -benchtime=1000x -memprofile=mem.out
go tool pprof -top -alloc_space mem.out
go tool pprof -top -inuse_space mem.out
```

| Sample type | What it measures at each allocation site |
|---|---|
| `alloc_space` | Total bytes allocated |
| `alloc_objects` | Total objects allocated |
| `inuse_space` | Bytes still live at the sampled collection |
| `inuse_objects` | Objects still live at that collection |

Each concatenation makes the previous prefix unnecessary. Its bytes
still count toward `alloc_space` and [collector work][gc]. A tiny slice
can keep a large array live. The profile points to the allocation site,
which may be far from the code retaining the slice.

Memory profiles sample allocations, including work outside the timed
loop. For a small experiment, `-memprofilerate=1` records every
allocation at substantial cost. Measure timing separately.

[gc]: ./32-stack-heap-and-garbage-collection.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Following a waiting goroutine

Save a second test beside `labels_test.go`. An unbuffered channel
requires the sender and receiver to meet for each value.

**`transfer_test.go`**

```go
package labels

import "testing"

func TestTransfer(t *testing.T) {
	const total = 1000
	out := make(chan int)
	go func() {
		defer close(out)
		for i := range total {
			out <- i
		}
	}()
	n := 0
	for range out {
		n++
	}
	if n != total {
		t.Fatalf("received %d values, want %d", n, total)
	}
}
```

```sh
go test -o transfer.test -run '^TestTransfer$' -trace=trace.out
go tool trace -pprof=sync trace.out > sync.out
go tool pprof -top transfer.test sync.out
```

`go tool trace trace.out` opens a timeline in a browser. Look for
goroutines that are running, ready or waiting. Change the channel to
`make(chan int, 16)` and capture a second trace. Both versions must
transfer 1,000 values. Compare time spent waiting and the
[cost of buffering](./26-channels.md#making-room-for-a-burst).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing another profile

| Symptom | Diagnostic |
|---|---|
| Waiting on channels or locks | `go test -blockprofile=block.out` |
| Many callers waiting for a mutex | `go test -mutexprofile=mutex.out` |
| Growing goroutine count | `pprof.Lookup("goroutine")` |
| A permanently blocked worker | `pprof.Lookup("goroutineleak")` |

The block profile points to waiting sites. The mutex profile attributes
contention to the holder's critical section, typically at unlock.

Use `runtime/pprof` to inspect current stacks. The goroutine leak profile
<sup>Go 1.27</sup> uses reachability to detect some permanent waits.
A channel still reachable from a running goroutine can hide a leak.
Review [worker exit paths][exit] too.

Collect one diagnostic at a time on representative work. Change one
thing, repeat the correctness tests and rerun the original benchmark
without profiling.

[exit]: ./29-concurrent-pipelines.md#stopping-partway-through

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [34. Benchmarks and allocations](./34-benchmarks-and-allocations.md) ·
[Contents](./README.md#contents)
