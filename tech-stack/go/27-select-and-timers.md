<a id="readme-top"></a>

## Select and timers

A **select** waits for one of several channel operations.
We can take the next available order, try to send without
waiting or give up when a timer fires.

### Choosing a ready case

Suppose each counter sends one final total, then closes its
channel. We need to keep reading the other counter after the
first finishes.

`combine.go`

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

A closed, empty channel is always ready to receive. Assigning
`nil` to the local parameter **disables** that case. We leave
the loop when both channels are nil. Without that loop condition,
a select with no enabled case and no default would block forever.

When several operations can proceed, Go makes a uniform
pseudo-random choice among them. Case order gives no priority.
Here the intermediate order can vary and the final sum stays
the same.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Trying without waiting

`offer.go`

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

The default case runs only when no communication can proceed.
Use it when the caller can retry, report a full queue or skip
an optional update. A tight loop with `default` can consume
a CPU while waiting. A send on a closed channel can still panic.

<details>
<summary><strong>Under the hood</strong> · What if building the value is expensive?</summary>

On entering a select, Go evaluates channel expressions and send
values once in source order, even for cases it won't choose.
In `case q <- prepare():` the call to `prepare` runs even if we
take `default`. A receive assignment's left side is evaluated
only when that case wins.

If work should start only when space is available, arrange to
reserve capacity first or queue a description of the work.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Setting a time limit

| Tool | When to use it |
|---|---|
| `time.After(d)` | One wait. Receive from it in a select alongside the result. |
| `time.NewTimer(d)` | One event we may want to stop or reset. Receive from `t.C`. |
| `time.NewTicker(d)` | Repeated events at a positive interval. Slow receivers can miss ticks. |
| [context.WithTimeout](./28-context-and-cancellation.md) | One budget that several calls should share. |

Create a timer **outside** the loop for an overall time limit.
Putting `time.After(d)` inside the loop starts a fresh interval
and creates a timer on each pass. For an idle timeout, reuse
a timer and call `t.Reset(d)` after each completed operation.

With a channel timer from `time.NewTimer`, a receive begun
after `Stop` or `Reset` returns won't get a stale event from
the old setting. Stopping a ticker doesn't close its channel.
Give a loop waiting for ticks its own way to exit. See
[testing timeouts](./33-testing-and-fuzzing.md#testing-a-deadline) for a deterministic test.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [26. Channels](./26-channels.md) · [Contents](./README.md#contents) · [28. Context and cancellation](./28-context-and-cancellation.md) →
