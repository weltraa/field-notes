<a id='top'></a>

## Channels

A **channel** carries values of one type between goroutines. Its capacity
determines how many values a sender can queue before waiting for a receiver.

### Sending and receiving

| Spelling | Meaning |
|---|---|
| `chan int` | Send and receive integers. |
| `chan<- int` | Send only. This side can also close the channel. |
| `<-chan int` | Receive only. |
| `ch <- n` | Send a copy of `n`. |
| `n := <-ch` | Receive one value. |
| `n, ok := <-ch` | Also check whether the value came from a send. |

```go
package main

import "fmt"

func send(out chan<- int) {
	defer close(out)
	for _, n := range []int{2, 4, 1} {
		out <- n
	}
}

func sum(in <-chan int) int {
	total := 0
	for n := range in {
		total += n
	}
	return total
}

func main() {
	ch := make(chan int)
	go send(ch)
	fmt.Println(sum(ch)) // => 7
}
```

`make(chan int)` creates an **unbuffered** channel. A send needs a
matching receiver. Calling `send(ch)` directly would block at the first
send before `sum` could start. The `range` loop reads until the channel
is closed and drained.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Making room for a burst

A **buffered** channel with capacity two lets two sends finish before
anyone receives. A third send would wait for space. The example uses
`for range 3` <sup>Go 1.22</sup> to attempt three receives after closing.

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 2)
	ch <- 0
	ch <- 3
	fmt.Println(len(ch), cap(ch)) // => 2 2
	close(ch)
	for range 3 {
		n, ok := <-ch
		fmt.Println(n, ok)
	}
	// => 0 true
	// => 3 true
	// => 0 false
}
```

Values from a single sender arrive in order. Concurrent senders can
interleave. `len(ch)` counts queued values at that instant. Another
receiver can take one before you do. Use [`select`][try] to try a receive
without waiting.

The standard runtime uses a circular buffer of slots and queues of waiting
senders and receivers. A large capacity reserves space for many elements.
Even an unbuffered channel can have blocked goroutines that retain data.

Sending a slice copies its descriptor. Both goroutines can still access
the backing array. Transfer exclusive access, [copy the elements][copy]
or coordinate later writes with the receiver.

[try]: ./27-select-and-timers.md#trying-without-waiting
[copy]: ./09-slices.md#copying-elements

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Nil and closed channels

| State | Send | Receive | Close |
|---|---|---|---|
| Nil | Blocks forever | Blocks forever | Panics |
| Open, unbuffered | Needs a receiver | Needs a sender | Signals the end |
| Open, buffered | Waits if full | Waits if empty | Keeps queued values |
| Closed | Panics | Drains, then returns zero and `false` | Panics |

The `false` in the final receive distinguishes the zero value supplied by
a closed channel from the zero sent earlier. Close a channel to announce
the end of a stream. One known result needs no close.

The sender responsible for the final send usually closes the channel.
With several senders, let a [coordinator](./29-concurrent-pipelines.md)
wait for all of them first. A receiver leaving early should signal
[cancellation](./28-context-and-cancellation.md). Closing a data channel
while another goroutine is sending to it can cause a panic.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [25. Goroutines](./25-goroutines.md) ·
[Contents](./README.md#contents) ·
[27. Select and timers](./27-select-and-timers.md) →
