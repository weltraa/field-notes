<a id='top'></a>

## Synchronization

When several goroutines can change the same data, decide which operations
must finish together. Even individually synchronized reads and writes can
leave a gap between checking a condition and acting on it.

### Protecting a rule

A quota cannot fall below zero. `Take` holds one lock across both the
check and the subtraction. With one unit left, only one caller can succeed.

```go
package main

import (
	"fmt"
	"sync"
)

type Quota struct {
	mu   sync.Mutex
	left int
}

func (q *Quota) Take(n int) bool {
	q.mu.Lock()
	defer q.mu.Unlock()
	if n <= 0 || n > q.left {
		return false
	}
	q.left -= n
	return true
}

func main() {
	q := Quota{left: 1}
	var wg sync.WaitGroup
	var ok [2]bool
	for i := range ok {
		wg.Go(func() { ok[i] = q.Take(1) })
	}
	wg.Wait()
	fmt.Println(ok[0] != ok[1], q.left) // => true 0
}
```

The zero value of `sync.Mutex` is unlocked. The mutex protects overlapping
calls to `Take`. The [`WaitGroup`](./25-goroutines.md) lets `main` read
`q.left` after both calls finish. Readers that can overlap a write must
use the same lock.

Use [pointer receivers](./14-methods-and-receivers.md). Never copy a
mutex or a struct containing it after first use. `go vet` catches many
accidental copies.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### How much belongs under a lock?

Keep the **critical section** large enough to protect the entire rule.
Copy the result you need, unlock, then perform slow I/O or call client
code. A callback can reenter the same method and block on the lock
you hold.

| Situation | Consider |
|---|---|
| Related fields or map entries | `sync.Mutex` around the whole operation |
| Many long reads and few writes | `sync.RWMutex` for concurrent readers |
| One independent counter | [Atomics][atomic] or combined local totals |
| One owner of the data | Requests over a [channel](./26-channels.md) |

A `sync.Mutex` is nonrecursive. Trying to take it again blocks until it
is released. Acquire multiple locks in a consistent order.

An `RWMutex` allows several readers with `RLock` and `RUnlock` or one
writer with `Lock` and `Unlock`. A waiting writer blocks new readers, so
avoid recursive read locks. To write after reading, release the read
lock, acquire the write lock and check the condition again. Measure the
extra bookkeeping before switching from a mutex.

`sync.Map` <sup>Go 1.9</sup> can help with write-once entries read many
times or mostly disjoint sets of keys. A typed map with a lock makes
rules across multiple keys easier to enforce.

[atomic]: ./31-atomics-and-the-memory-model.md#counting-events

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Doing the work once

`sync.Once` runs an initializer on the first call to `Do`. Concurrent
callers wait for it to finish. The wrappers `sync.OnceFunc`,
`sync.OnceValue` and `sync.OnceValues` <sup>Go 1.21</sup> return functions
with zero, one and two results respectively.

```go
package main

import (
	"fmt"
	"strconv"
	"sync"
)

func main() {
	load := sync.OnceValues(func() (int, error) {
		fmt.Println("parsing")
		return strconv.Atoi("42")
	})
	fmt.Println(load())
	fmt.Println(load())
	// => parsing
	// => 42 <nil>
	// => 42 <nil>
}
```

`OnceValues` keeps both results, including any error. A transient failure
may need a retry policy. Callers that change a shared result such as a
map still need synchronization.

If an initializer panics, `Once.Do` considers the attempt complete. The
three wrappers repeat the panic on subsequent calls.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Waiting for a condition

A `sync.Cond` lets goroutines wait for a condition involving several
fields under one lock.

1. Hold the associated lock while checking the condition. For an empty
   queue, wait with `for len(queue) == 0 { cond.Wait() }`.
2. `Wait` releases the lock as it starts waiting. A producer updates the
   queue under the same lock and can wake one waiter with `Signal` or
   all with `Broadcast`.
3. `Wait` reacquires the lock before returning. Another consumer may have
   taken the item first, so the loop checks again.

For a simple stream, a [channel](./26-channels.md#nil-and-closed-channels)
already handles waiting, delivery and the end of input.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [29. Concurrent pipelines](./29-concurrent-pipelines.md) ·
[Contents](./README.md#contents) ·
[31. Atomics and the memory model](./31-atomics-and-the-memory-model.md) →
