<a id="readme-top"></a>

## Goroutines

A **goroutine** is a function executing independently of the
one that started it. Two tasks are concurrent when their work
can overlap in time. Running them in parallel also requires
resources to execute both at once.

### Starting a goroutine

Suppose two counters have finished taking orders. We can add
one counter's sales while a worker adds the other's.

`totals.go`

```go
package main

import "fmt"

func sum(orders []int) int {
	total := 0
	for _, cups := range orders {
		total += cups
	}
	return total
}

func main() {
	front := []int{2, 4}
	window := []int{1, 3}
	done := make(chan int)
	go func() {
		done <- sum(front)
	}()
	other := sum(window)
	fmt.Println(other + <-done) // => 10
}
```

`go f(x)` evaluates the function and its arguments in the
calling goroutine, then starts the call. Its return values
would be discarded. Here the [closure](./7-closures-and-defer.md) sends the total
through a [channel](./26-channels.md). `<-done` waits for that value.

The two tasks only read their inputs. Each computes its own
subtotal, so there's no shared running count to protect.
For four integers a plain loop would usually be cheaper.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Waiting for several tasks

When we already know where each result belongs, workers can
fill separate positions and signal completion as a group.

`branches.go`

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	orders := [][]int{{2, 4}, {1, 3}, {5}}
	totals := make([]int, len(orders))
	var wg sync.WaitGroup
	for i, batch := range orders {
		wg.Go(func() {
			for _, cups := range batch {
				totals[i] += cups
			}
		})
	}
	wg.Wait()
	fmt.Println(totals) // => [6 4 5]
}
```

Each iteration [declares its own](./7-closures-and-defer.md#keeping-state-between-calls)
`i` and `batch`. Each worker writes a different element.
Concurrent `append` to a shared slice variable would race.
We read the whole slice only after `Wait` returns.

- `wg.Go(f)` counts the task, starts it and marks it done
  when `f` returns. The function mustn't panic.
- Start the first task before waiting on an empty group. To
  reuse a group for another batch, let previous waits return.
- With manual counting, call `wg.Add(1)` **before** starting
  the goroutine and arrange `defer wg.Done()` inside it.
  Incrementing from inside can let the caller finish too early.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### When does a worker stop?

Plan the exit before starting the worker. A return from `main`
ends the program. It doesn't join the remaining goroutines.
Sleeping for a guessed duration provides no completion guarantee.

| Situation | How to finish |
|---|---|
| One result | Receive the result. Plan for a caller that might leave early. |
| Several independent calls | Use a `WaitGroup` and arrange how to report errors. |
| A stream of work | Close the input when the last sender finishes. |
| An abandoned request | [Cancel](./28-context-and-cancellation.md) it, make blocking operations observe the signal and wait for the workers. |

<details>
<summary><strong>Under the hood</strong> · Does each goroutine get a thread?</summary>

The Go runtime schedules many goroutines on operating system
threads. A goroutine blocked on a channel can let another run.
`GOMAXPROCS` limits simultaneous execution of Go code. It
doesn't cap the total number of goroutines or threads.

Each worker needs stack space, scheduling work and any data
it keeps reachable. A permanently blocked worker can retain
an entire request. [Bound concurrency](./29-concurrent-pipelines.md) when input can
grow without limit.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [24. JSON and HTTP](./24-json-and-http.md) · [Contents](./README.md#contents) · [26. Channels](./26-channels.md) →
