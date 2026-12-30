<a id='top'></a>

## Goroutines

A **goroutine** executes a function independently of the caller. Concurrent
tasks can make progress over the same period. Parallel execution means
they run at the same instant.

### Starting a goroutine

`go f(x)` evaluates the function and its arguments in the calling
goroutine, then starts the call in a new goroutine. Go discards any
return values. A [channel](./26-channels.md) can carry a result back.

```go
package main

import "fmt"

func sum(values []int) int {
	total := 0
	for _, n := range values {
		total += n
	}
	return total
}

func main() {
	data := []int{2, 4, 1, 3}
	left := make(chan int)
	go func() {
		left <- sum(data[:2])
	}()
	right := sum(data[2:])
	fmt.Println(<-left + right) // => 10
}
```

The [closure](./07-closures-and-defer.md) and its caller only read `data`.
Each keeps its own subtotal. The receive `<-left` waits for the other
subtotal. For four integers, a single loop is usually cheaper.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Waiting for several tasks

`sync.WaitGroup` tracks unfinished tasks. Its `Go` method <sup>Go 1.25</sup>
counts a task, starts it and marks it done when the function returns.
The function must not panic.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	rows := [][]int{{2, 4}, {1, 3}, {5}}
	totals := make([]int, len(rows))
	var wg sync.WaitGroup
	for i, row := range rows {
		wg.Go(func() {
			for _, n := range row {
				totals[i] += n
			}
		})
	}
	wg.Wait()
	fmt.Println(totals) // => [6 4 5]
}
```

The `range` clause declares a fresh `i` and `row` on each iteration
<sup>Go 1.22</sup>. Each worker writes a distinct element. After `Wait`
returns, the caller can read the finished slice. Concurrent calls to
`append` that update the same slice variable would still
[race](./31-atomics-and-the-memory-model.md).

- Start the first task before waiting on an empty group. Reuse a group
  for a new batch only after all previous waits return.
- For manual counting, call `wg.Add(1)` before starting the goroutine and
  `defer wg.Done()` inside it. Adding inside can let `Wait` return early.
- Never copy a group after first use. Arrange a separate way to report
  errors to the caller.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### When does a worker stop?

Returning from `main` ends the program even if goroutines are still
running. Sleeping for a guessed interval gives no completion guarantee.

| Work | How to finish |
|---|---|
| A single result | Receive it or let the sender detect cancellation. |
| A batch of calls | Wait for the group. |
| A stream | Close the input after the final send. |
| An abandoned request | Cancel the work, unblock it and wait for it to exit. |

The runtime schedules goroutines on operating system threads. When one
goroutine blocks on a channel, another can run. `GOMAXPROCS` limits how
many threads execute Go code simultaneously. The total number of threads
or goroutines can be higher.

Each worker costs stack space and scheduling time. A permanently blocked
worker can keep a whole request alive. [Bound the number of workers][pool]
and make blocking operations observe [cancellation][cancel]. The
`goroutineleak` profile <sup>Go 1.27</sup> can identify some workers
that can never wake up.

[pool]: ./29-concurrent-pipelines.md#bounding-the-work
[cancel]: ./28-context-and-cancellation.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [24. JSON and HTTP](./24-json-and-http.md) ·
[Contents](./README.md#contents) ·
[26. Channels](./26-channels.md) →
