<a id='top'></a>

## Select and timers

A `select` waits for one of several [channel](./26-channels.md) operations.
The cases can include a timer or a cancellation signal.

### Choosing a ready case

Go makes a uniform pseudo-random choice among ready operations. Case
order gives no priority. Here either input can supply the first value
and the final sum stays the same.

```go
package main

import "fmt"

func combine(a, b <-chan int) int {
	total := 0
	for a != nil || b != nil {
		select {
		case n, ok := <-a:
			if !ok {
				a = nil
				continue
			}
			total += n
		case n, ok := <-b:
			if !ok {
				b = nil
				continue
			}
			total += n
		}
	}
	return total
}

func main() {
	a, b := make(chan int, 1), make(chan int, 1)
	a <- 3
	b <- 4
	close(a)
	close(b)
	fmt.Println(combine(a, b)) // => 7
}
```

A closed, drained channel is always ready to receive. Setting the local
parameter to `nil` disables that case. The loop exits when both inputs
are nil. A `select` with all channels nil and no `default` blocks forever.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Trying without waiting

`default` runs only when no communication can proceed. A caller can retry
later or drop an optional update if the queue is full.

```go
package main

import "fmt"

func offer(q chan<- int, n int) bool {
	select {
	case q <- n:
		return true
	default:
		return false
	}
}

func main() {
	q := make(chan int, 1)
	fmt.Println(offer(q, 2)) // => true
	fmt.Println(offer(q, 3)) // => false
	fmt.Println(<-q)         // => 2
}
```

Go evaluates channel expressions and values to send once in source order
on entry. In `case q <- prepare():`, `prepare` runs even if `default` wins.
Queue a description of expensive work or reserve capacity before starting
it. A receive assignment's left side is evaluated only if its case wins.

A loop that repeatedly takes `default` can consume a CPU while waiting.
A send on a closed channel can panic even with a `default` case.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Setting a time limit

| Tool | Use |
|---|---|
| `time.After(d)` | Wait once with `case <-time.After(d):`. |
| `time.NewTimer(d)` | Wait on `t.C` for one event you can stop or reset. |
| `time.NewTicker(d)` | Request repeated ticks at a positive interval. |
| `context.WithTimeout` | Share one [deadline][ctx] across several calls. |

[ctx]: ./28-context-and-cancellation.md

Create one timer outside a loop for an overall time limit. Calling
`time.After(d)` inside starts a fresh interval and creates a timer on
every pass. For an idle timeout, reuse a timer and call `t.Reset(d)`
after each completed operation.

Timer channels are synchronous <sup>Go 1.23</sup>. A receive started
after `Stop` or `Reset` returns cannot pick up a stale event from the
previous setting. A ticker can drop ticks for slow receivers. Stopping it
leaves its channel open, so give the receiving loop another way to exit.

See [testing a deadline](./33-testing-and-fuzzing.md#testing-a-deadline)
for a deterministic timeout test.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [26. Channels](./26-channels.md) ·
[Contents](./README.md#contents) ·
[28. Context and cancellation](./28-context-and-cancellation.md) →
