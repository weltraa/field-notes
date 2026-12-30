<a id='top'></a>

## Atomics and the memory model

The [Go memory model](https://go.dev/ref/mem) specifies when a goroutine
can rely on a write made by another. A program can establish that order
even when the scheduler runs the goroutines in different ways.

### Publishing a result

```go
package main

import "fmt"

func main() {
	var result string
	ready := make(chan struct{})
	go func() {
		result = "done"
		close(ready)
	}()
	<-ready
	fmt.Println(result) // => done
}
```

The worker writes `result` before closing `ready`. The close synchronizes
with the receive that observes the closed channel. The caller reads
`result` after that receive. Together these steps establish a
**happens-before** relationship from the write to the read.

A **data race** occurs when two accesses to one memory location lack
happens-before ordering, at least one writes and at least one is
non-atomic. A race-free program behaves as if its goroutines' operations
ran in some sequentially consistent order. Several interleavings and
therefore several results can still be valid.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Which operations establish order?

| Earlier operation | Later operation |
|---|---|
| `go` statement | Start of the new goroutine |
| Channel send | Completion of its matching receive |
| Channel close | Receive reporting `ok == false` |
| Unbuffered receive | Completion of its matching send |
| `mu.Unlock()` | Return from a later `mu.Lock()` on that mutex |
| Return from a task in `wg.Go` | Return from a `Wait` it unblocks |
| Atomic operation | Another atomic operation that observes its effect |

Goroutine exit alone supplies no such ordering. Neither does `time.Sleep`.
If the worker continues writing after signaling, use another handoff or
a [lock](./30-synchronization.md).

On a channel of capacity `C`, receive number `k` synchronizes before the
completion of send number `k+C`, counting from one. With capacity one,
the first send can finish before the first receive even starts. Even on
an unbuffered channel, the receiver can still be processing the value
after the send returns. Use an explicit acknowledgment for completed work.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Counting events

`atomic.Int64` <sup>Go 1.19</sup> provides an integer counter whose `Add`
method reads, updates and writes the value in one indivisible operation.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var count atomic.Int64
	var wg sync.WaitGroup
	for range 2 {
		wg.Go(func() {
			for range 100 {
				count.Add(1)
			}
		})
	}
	wg.Wait()
	fmt.Println(count.Load()) // => 200
}
```

With `count.Store(count.Load() + 1)`, two workers can read the same old
value and lose an increment. The [race detector][race] cannot diagnose
that logic error because each individual access is atomic.

[race]: ./33-testing-and-fuzzing.md#looking-for-races

Operations in [`sync/atomic`](https://pkg.go.dev/sync/atomic) behave as if
they occur in one sequentially consistent order. Access the shared counter
consistently through atomic operations. Never copy a typed atomic after
first use.

Frequent writes to one cache line can make cores wait for each other.
Even independent counters can interfere if they share a line, an effect
called **false sharing**. Try combining local totals before adding padding.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Publishing several fields

Build an immutable snapshot before publishing it through an
`atomic.Pointer[T]` <sup>Go 1.19</sup>. A reader loads the pointer once
so all fields come from the same version.

```go
package main

import (
	"fmt"
	"sync/atomic"
)

type Size struct {
	Width, Height int
}

func main() {
	var current atomic.Pointer[Size]
	current.Store(&Size{Width: 2, Height: 3})
	old := current.Swap(&Size{Width: 4, Height: 5})
	size := current.Load()
	fmt.Println(old.Width, size.Width*size.Height) // => 2 20
}
```

The initial pointer is nil. Initialize it before readers start or check
for nil. Publishing a pointer leaves later writes to its target unprotected.
For several mutable fields that must change together, prefer a mutex.

`Swap` installs a new value and returns the previous one.
`CompareAndSwap(old, next)` stores only if the current value still equals
`old`. In a retry loop, reload and recompute after a failed comparison.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [30. Synchronization](./30-synchronization.md) ·
[Contents](./README.md#contents) ·
[32. Stack, heap and garbage collection][next] →

[next]: ./32-stack-heap-and-garbage-collection.md
