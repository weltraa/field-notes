<a id="readme-top"></a>

## Atomics and the memory model

A worker finishes writing a receipt. When can another
goroutine read it? The [Go memory model](https://go.dev/ref/mem)
gives us ordering rules we can use even when the scheduler
runs the two goroutines in an unexpected order.

### Publishing a result

`publish.go`

```go
package main

import "fmt"

func main() {
	var receipt string
	ready := make(chan struct{})
	go func() {
		receipt = "paid"
		close(ready)
	}()
	<-ready
	fmt.Println(receipt) // => paid
}
```

The worker writes `receipt` before closing `ready`. The close
synchronizes with the receive that observes the closed channel.
The read comes after that receive. Following these steps gives
us a **happens-before** relationship from the write to the read.

A **data race** involves conflicting accesses to the same
memory location, at least one a write, with no happens-before
ordering, unless all the conflicting accesses are atomic.
A race-free Go program behaves as if the goroutines' operations
were interleaved in a sequentially consistent order. Several
different interleavings may still be possible.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Which operations establish order?

| Earlier operation | Later operation |
|---|---|
| `go` statement starting a goroutine | Start of its execution. |
| Channel send | Completion of its matching receive. |
| Close | Receive that returns the zero value because the channel is closed. |
| Receive on an unbuffered channel | Completion of its matching send. |
| `mu.Unlock()` | Return from a later `mu.Lock()` on the same mutex. |
| Return from a function passed to `wg.Go` | Return from the `Wait` it unblocks. |
| An atomic operation | Another atomic operation that observes its effect. |

Goroutine exit alone supplies no such edge. Neither does
`time.Sleep`. If a worker continues modifying the receipt
**after** signaling, we need a fresh handoff or a lock.

<details>
<summary><strong>Under the hood</strong> · Can a buffer change which writes are visible?</summary>

With capacity `C`, receive number `k` synchronizes before
completion of send number `k+C`, counting from one. With zero
capacity the sender must meet the receiver. With capacity one
the first send can finish before the first receive even starts.

A program that uses the return of a send as proof that the
receiver has reached that point can break when we add a buffer.
Use an explicit acknowledgment for work that must be finished
after receipt.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting completed orders

`completed.go`

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var done atomic.Int64
	var wg sync.WaitGroup
	for range 2 {
		wg.Go(func() {
			for range 100 {
				done.Add(1)
			}
		})
	}
	wg.Wait()
	fmt.Println(done.Load()) // => 200
}
```

`Add` combines the read, increment and write into one atomic
operation. `done.Store(done.Load() + 1)` permits two workers
to read the same count and lose an update. That logical error
can pass the [race detector](./33-testing-and-fuzzing.md) because each access is atomic.

The operations in [sync/atomic](https://pkg.go.dev/sync/atomic)
behave as if they occur in one sequentially consistent order.
Use atomic operations consistently for a shared variable.
Don't copy a typed atomic after first use.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Publishing several fields

`prices_live.go`

```go
package main

import (
	"fmt"
	"sync/atomic"
)

type Menu struct {
	Tea  int
	Milk int
}

func main() {
	var menu atomic.Pointer[Menu]
	menu.Store(&Menu{Tea: 250, Milk: 30})
	old := menu.Swap(&Menu{Tea: 270, Milk: 35})
	current := menu.Load()
	fmt.Println(old.Tea, current.Tea+current.Milk) // => 250 305
}
```

Build a complete immutable snapshot before publishing the
pointer. A reader loads once and uses that version for both
fields. The zero pointer is nil, so initialize it before readers
start or handle nil. Publishing a pointer doesn't make later
changes to its contents atomic.

`Swap` returns the old value. `CompareAndSwap(old, next)` only
stores when the current value still equals `old`. In a retry
loop, reload and recompute after a failed comparison. For a
rule spanning mutable fields prefer a [mutex](./30-synchronization.md).

**Can a counter slow us down?** Frequent writes to one cache
line can make cores wait for one another. Even nearby independent
counters can interfere through **false sharing**. Try combining
local totals before adding padding or more atomic operations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [30. Synchronization](./30-synchronization.md) · [Contents](./README.md#contents) · [32. Stack, heap and garbage collection](./32-stack-heap-and-garbage-collection.md) →
