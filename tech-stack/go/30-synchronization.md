<a id="readme-top"></a>

## Synchronization

Two clerks try to sell the last cup. A check followed by a
separate update would let both clerks see it on the shelf.
We need one operation that checks the stock and changes it
while other clerks wait.

### Protecting a rule

`reserve.go`

```go
package main

import (
	"fmt"
	"sync"
)

type Stock struct {
	mu   sync.Mutex
	cups int
}

func (s *Stock) Reserve(n int) bool {
	s.mu.Lock()
	defer s.mu.Unlock()
	if n <= 0 || n > s.cups {
		return false
	}
	s.cups -= n
	return true
}

func main() {
	s := Stock{cups: 1}
	var wg sync.WaitGroup
	var sold [2]bool
	for i := range sold {
		wg.Go(func() { sold[i] = s.Reserve(1) })
	}
	wg.Wait()
	fmt.Println(sold[0] != sold[1], s.cups) // => true 0
}
```

The zero value of `sync.Mutex` is unlocked. A single call to
`Reserve` holds the lock across the check and subtraction.
Only one clerk succeeds. We can read the final count without
the lock after `Wait` because no other worker can still be
changing it. During sales, readers need the same protection.

Use [pointer receivers](./14-methods-and-receivers.md) and never copy an in-use lock
or a struct containing one. `go vet` can find many accidental
copies. Waiting on a group coordinates completion. It doesn't
protect overlapping calls to `Reserve`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### How much belongs under a lock?

Keep the **critical section** large enough to protect the whole
rule. Copy the result we need, unlock, then perform slow I/O or
call client code. A callback might call us again and wait for
the very lock we hold.

| Situation | Consider |
|---|---|
| A few related fields or a map with updates | `sync.Mutex` around all accesses that may overlap a write. |
| Many long reads and few writes | `sync.RWMutex` with `RLock` and `RUnlock` for readers. Measure the extra bookkeeping. |
| One independent counter | [atomic.Int64](./31-atomics-and-the-memory-model.md) or local counts combined at the end. |
| Work belongs to one goroutine | Send requests over a [channel](./26-channels.md). |
| Write-once entries with many readers, or mostly disjoint sets of keys | `sync.Map` can help. A typed map and a lock are simpler for related updates. |

A mutex is nonrecursive. Taking it twice without unlocking
blocks. If several locks are necessary, acquire them in a
consistent order. Don't upgrade an `RLock` directly to `Lock`.
Release it, take the write lock and check the condition again.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Doing the work once

`catalog.go`

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	load := sync.OnceValues(func() (string, error) {
		fmt.Println("loading")
		return "tea", nil
	})
	for range 2 {
		name, err := load()
		if err != nil {
			fmt.Println(err)
			return
		}
		fmt.Println(name)
	}
	// => loading
	// => tea
	// => tea
}
```

`sync.Once.Do` runs one initialization. `sync.OnceFunc` wraps
a function with no results. `OnceValue` and `OnceValues` keep
one and two results respectively. Concurrent callers can all
use the returned function.

**Will a failed load be retried?** The error is a result too.
`OnceValues` keeps it. For a temporary failure, a retry policy
may be more useful. A shared result such as a map still needs
protection if callers can modify it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Waiting for a condition

<details>
<summary><strong>Under the hood</strong> · Why does a condition variable need a loop?</summary>

A `sync.Cond` has an associated lock. Hold that lock while
checking a condition such as `len(queue) == 0`. While it's
true, call `cond.Wait()`. The call releases the lock as it
starts waiting and reacquires it before returning.

A producer changes the condition under the lock and can call
`Signal` to wake one waiter or `Broadcast` to wake them all.
Another consumer might take the item before this waiter gets
the lock back. Recheck the condition every time.

</details>

For a simple stream of jobs, a channel already handles waiting,
delivery and [end of input](./26-channels.md#nil-and-closed-channels).
A condition variable helps when readiness depends on several
fields protected by one lock.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [29. Concurrent pipelines](./29-concurrent-pipelines.md) · [Contents](./README.md#contents) · [31. Atomics and the memory model](./31-atomics-and-the-memory-model.md) →
