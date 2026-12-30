<a id='top'></a>

## Stack, heap and garbage collection

A pointer to a local variable remains usable after the function returns.
Go guarantees the lifetime of the value. The compiler decides where to
store it. To understand memory use, follow what the program can still
reach.

### Stack and heap

| Storage in the standard implementation | Typical use |
|---|---|
| Registers | Small intermediate values |
| Goroutine stack | Call frames and local data with suitable lifetimes |
| Heap | Objects that outlive a call or are unsuitable for its stack |
| Static storage | Package data and constants that need storage |

Registers are limited. Values may move to memory. A goroutine's stack
can grow and shrink, and growing it can involve copying. Deep recursion
or large local arrays can increase space per worker. A [slice][slice]
descriptor and its backing array can have different storage locations
and lifetimes.

[slice]: ./09-slices.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Escape analysis

The compiler uses **escape analysis** to determine whether references
to a value can outlive its storage. Each call below creates a separate
variable, even when both end up holding the same number.

**`point.go`**

```go
package main

import "fmt"

type Point struct {
	X int
}

func point(x int) *Point {
	p := Point{X: x}
	return &p
}

func main() {
	a := point(7)
	b := point(8)
	a.X++
	fmt.Println(a.X, b.X, a == b) // => 8 8 false
}
```

Use the standard compiler's diagnostics to inspect inlining and escapes.

```sh
go build -gcflags='-m=2' point.go
```

Compiled separately, `point` must let `p` outlive the call. A diagnostic
such as `moved to heap: p` describes that decision. After inlining into
`main`, the compiler can see how the pointer is used. It may keep the
value on the stack or eliminate its storage entirely.

Passing values to `fmt.Println` can introduce other escapes. Read the
full diagnostic path and check [allocations][alloc] for the operation
that matters.

[alloc]: ./34-benchmarks-and-allocations.md#reading-the-columns

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Following live data

The standard runtime uses concurrent **mark and sweep**. It traces
objects from roots such as globals and live stack pointers, then reclaims
space occupied by unreachable objects. An unreachable cycle can be
collected. A single global reference can keep an entire graph alive.

Most work overlaps application code. The runtime also pauses briefly,
uses write barriers to track pointer updates and can ask allocating
goroutines to help the collector.

- A small [substring][text] can retain the whole input. A copy may help.
- Shortening a slice of pointers can leave stale references in its backing
  array. [Clear unused slots][clear] when you own that storage.
- A blocked [goroutine][worker] can retain its arguments. Give it an exit
  path.
- Release external resources explicitly. Collection has no deadline for
  [closing a file](./23-files-and-streams.md).

[text]: ./11-strings-bytes-and-runes.md#building-and-keeping-text
[clear]: ./09-slices.md#keeping-a-small-part
[worker]: ./25-goroutines.md#when-does-a-worker-stop

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Trading memory for CPU time

Measure the live heap and allocation rate before changing either setting
in the [Go garbage collector guide](https://go.dev/doc/gc-guide).

- `GOGC` controls the growth allowed between collections. A higher value
  usually permits more memory use and less frequent collection.
- `GOMEMLIMIT` <sup>Go 1.19</sup> sets a soft limit on runtime-managed
  memory, including stacks. Leave room for external allocations. A limit
  close to the live set can spend substantial CPU time reclaiming little.

The heap goal targets the end of the next collection. Estimate it using
the live heap measured after the last collection plus
`(live heap + scannable roots) × GOGC / 100`. With 40 MiB live and 4 MiB
of roots, the default `GOGC=100` suggests 84 MiB. At `50` the estimate is
62 MiB. Collection starts earlier and the runtime can adjust the goal for
minimum sizes and memory limits.

Reclaimed space can remain available to Go before the operating system
gets it back. Compare [allocation and live heap profiles][heap] when
investigating a possible leak.

[heap]: ./35-profiling-and-tracing.md#allocated-and-retained-bytes

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [31. Atomics and the memory model](./31-atomics-and-the-memory-model.md) ·
[Contents](./README.md#contents) ·
[33. Testing and fuzzing](./33-testing-and-fuzzing.md) →
