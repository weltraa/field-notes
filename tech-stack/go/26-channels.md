<a id="readme-top"></a>

## Channels

A **channel** carries values of one type between goroutines.
One counter can send orders while the kitchen receives them.
The channel also tells us when one side has to wait.

### Sending an order

`kitchen.go`

```go
package main

import "fmt"

func send(orders chan<- int) {
	defer close(orders)
	for _, cups := range []int{2, 4, 1} {
		orders <- cups
	}
}

func total(orders <-chan int) int {
	n := 0
	for cups := range orders {
		n += cups
	}
	return n
}

func main() {
	orders := make(chan int)
	go send(orders)
	fmt.Println(total(orders)) // => 7
}
```

| Spelling | Meaning |
|---|---|
| `chan int` | A channel we can send to and receive from. |
| `chan<- int` | A send-only view. This side can also close the channel. |
| `<-chan int` | A receive-only view. |
| `orders <- cups` | Send a copy of `cups`. |
| `cups := <-orders` | Receive one value. |
| `cups, ok := <-orders` | Find out whether the value came from a send. |

The channel above is **unbuffered**. A send needs a matching
receiver. Calling `send(orders)` directly would block on the first
order before `total` could start. Starting a goroutine lets the
two sides meet.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Making room for a burst

`buffer.go`

```go
package main

import "fmt"

func main() {
	orders := make(chan int, 2)
	orders <- 0
	orders <- 3
	fmt.Println(len(orders), cap(orders)) // => 2 2
	close(orders)
	for range 3 {
		cups, ok := <-orders
		fmt.Println(cups, ok)
		// => 0 true
		// => 3 true
		// => 0 false
	}
}
```

A buffer of two lets us finish two sends before anyone receives.
A third send would wait for space. A single sender's values
arrive in order. With several senders, the order in which they
get to send can vary.

`len(ch)` is just the number of queued values at that instant.
Another worker could take one before we receive. For a
nonblocking attempt use [select](./27-select-and-timers.md#trying-without-waiting).

<details>
<summary><strong>Under the hood</strong> · What does the buffer hold?</summary>

The standard runtime keeps a circular array of slots, indices,
a count and queues for waiting senders and receivers. A large
buffer of large structs reserves room for all those values.
An unbuffered channel needs no queue of stored values, though
blocked goroutines still take space.

Sending a slice copies its description. The array can be shared
even after the receive. Either give up access until the receiver
returns it, [clone](./9-slices.md#copying-elements) the elements or coordinate
access. The channel orders the handoff. It doesn't freeze the data.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Nil and closed channels

| State | Send | Receive | Close |
|---|---|---|---|
| Nil | Blocks forever | Blocks forever | Panics |
| Open, unbuffered | Wait for a receiver | Wait for a sender | Signals the end |
| Open, buffered | Wait if full | Wait if empty | Keeps queued values available |
| Closed | Panics | Drain queued values, then get the zero value and `false` immediately | Panics |

Close a channel to tell receivers that no more values will
arrive. A `range` loop finishes after the channel is closed
and drained. One known result needs no close.

The sender responsible for the last send usually closes the
channel. When several workers send, let a [coordinator](./29-concurrent-pipelines.md)
wait for all of them before closing it. A receiver that quits
early should signal [cancellation](./28-context-and-cancellation.md). Closing the data channel
while a sender is still using it can cause a panic.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [25. Goroutines](./25-goroutines.md) · [Contents](./README.md#contents) · [27. Select and timers](./27-select-and-timers.md) →
