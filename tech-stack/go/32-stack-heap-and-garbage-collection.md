<a id="readme-top"></a>

## Stack, heap and garbage collection

A function returns the address of a local variable. Another
one builds a large list and returns only its first element.
Which call keeps more memory alive? Start by following the
values the caller can still reach.

### Stack and heap

Every call has parameters, results and local variables. Go
guarantees that a pointer to a local variable remains usable
after the call if we return it. It leaves the storage decision
to the implementation.

| Storage in the standard implementation | Typical use | Cost |
|---|---|---|
| Registers | Small intermediate values | Limited space. Values may need to move to memory. |
| Goroutine stack | Call frames and local data with suitable lifetimes | Space for active calls. Growing a stack can require copying it. |
| Heap | Data shared beyond a call or unsuitable for its stack | Allocation, tracking live objects and reclaiming space. |
| Static storage | Package data and constants that need storage | Global references can keep other data live for the whole program. |

A goroutine's stack can grow and shrink. Deep recursion and
large local arrays can increase the space needed by each worker.
A [slice](./9-slices.md) description and its backing array can have
different lifetimes and storage locations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Escape analysis

`ticket.go`

```go
package main

import "fmt"

type Ticket struct {
	ID int
}

func ticket(id int) *Ticket {
	t := Ticket{ID: id}
	return &t
}

func main() {
	a := ticket(7)
	b := ticket(8)
	a.ID++
	fmt.Println(a.ID, b.ID, a == b) // => 8 8 false
}
```

The two calls give us independent tickets. With the standard
compiler, ask why a particular variable might need heap storage.

```sh
go build -gcflags='-m=2' ticket.go
```

Look for the lines about `ticket` and `t`. The wording and
locations can change with optimization. `-m=2` reports compiler
decisions, including inlining and escape analysis.

<details>
<summary><strong>Under the hood</strong> · Can a variable escape and still cost nothing at the call site?</summary>

Compiled on its own, `ticket` must let `t` outlive its call.
A diagnostic such as `moved to heap: t` describes that decision.
If the compiler inlines the call into `main`, it can see both
the address and its uses together. It may keep that particular
ticket on the stack or eliminate its storage entirely.

Passing a value to `fmt.Println` can introduce other escapes.
Read the full path in the diagnostic and check the
[allocation count](./34-benchmarks-and-allocations.md) in the operation we care about.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Following live data

The **garbage collector** finds data reachable through roots
such as live stack pointers and globals. Suppose a queue points
to an order and the order points to a receipt. Keeping the queue
can keep all three objects alive. A cycle with no path from a
root can be collected.

The standard runtime uses concurrent **mark and sweep**. It
marks reachable objects, then makes space occupied by unreachable
ones available for reuse. Most work overlaps application code.
There are also short pauses, write barriers to track pointer
updates and times when allocating goroutines help the collector.

- Keeping a tiny [substring](./11-strings-bytes-and-runes.md#building-and-keeping-text)
  can retain an entire input line. A small copy may save space.
- Shortening a slice of pointers can leave old references in
  its backing array. [Clear the old slots](./9-slices.md#keeping-a-small-part)
  if we own that storage.
- A blocked [worker](./25-goroutines.md#when-does-a-worker-stop) can still hold
  its arguments. Give it an exit path.
- Release files and other external resources explicitly. Garbage
  collection has no deadline for [closing a file](./23-files-and-streams.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Trading memory for CPU time

The [GC guide](https://go.dev/doc/gc-guide) describes two settings
for the standard runtime. Measure the live set and allocation
rate before tuning either.

| Setting | Effect |
|---|---|
| `GOGC` | Controls how much growth to allow between collections. A higher number usually trades more memory for less frequent collection. |
| `GOMEMLIMIT` | Soft limit on memory managed by the runtime, including stacks. Leave space for memory outside the runtime. |

<details>
<summary><strong>Under the hood</strong> · What does a target of 100 mean?</summary>

A useful estimate for the heap goal is the live heap plus
`(live heap + scannable roots) × GOGC / 100`. With 40 MiB
live and 4 MiB of roots, the default `GOGC=100` suggests
roughly 84 MiB. At `50` the estimate becomes 62 MiB.

This is a target for the end of a collection. The runtime
starts earlier, accounts for minimum sizes and can adjust the
goal under a memory limit. A limit close to the live set can
spend substantial CPU time collecting little garbage.

</details>

Freed space can remain available to Go before the operating
system gets it back. Compare [allocation and live heap profiles](./35-profiling-and-tracing.md)
before interpreting a process's memory use as a leak.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [31. Atomics and the memory model](./31-atomics-and-the-memory-model.md) · [Contents](./README.md#contents) · [33. Testing and fuzzing](./33-testing-and-fuzzing.md) →
