<a id='top'></a>

## Context and cancellation

A `context.Context` <sup>Go 1.7</sup> carries a cancellation signal, an
optional deadline and request-scoped values across API boundaries.

### Passing a context

Pass `ctx context.Context` first and forward it to helpers. Goroutines
can share a context. Avoid storing it in a long-lived struct or passing
`nil`.

| Operation | Purpose |
|---|---|
| `context.Background()` | Start a command or test. |
| `r.Context()` | Follow the lifetime of an incoming HTTP request. |
| `context.TODO()` | Mark a parent that still needs to be supplied. |
| `context.WithCancel(parent)` | Give the caller a way to cancel work. |
| `context.WithDeadline(parent, t)` | Set an absolute deadline. |
| `context.WithTimeout(parent, d)` | Set a deadline relative to now. |

The last three calls return a child context and a cancel function.
Canceling the parent cancels these children. Canceling a child leaves the
parent alone. A child cannot extend an earlier parent deadline.

Call the returned cancel function on every path, even after success, to
release resources promptly. `defer cancel()` works when the operation
lasts until the function returns.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Waiting for a result

`ctx.Done()` returns a channel that closes on cancellation. For a context
that can never be canceled, it can be nil. After the channel closes,
`ctx.Err()` reports `context.Canceled` or `context.DeadlineExceeded`.

```go
package main

import (
	"context"
	"errors"
	"fmt"
)

func wait(ctx context.Context, results <-chan int) (int, error) {
	select {
	case n, ok := <-results:
		if !ok {
			return 0, errors.New("no result")
		}
		return n, nil
	case <-ctx.Done():
		return 0, ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 0)
	defer cancel()
	_, err := wait(ctx, make(chan int))
	fmt.Println(errors.Is(err, context.DeadlineExceeded)) // => true
}
```

The zero duration sets an expired deadline. With no sender, cancellation
is the only ready case. If a result were also ready, [`select`][select]
could choose either case. Checking `ctx.Err()` before the next unit of
work can avoid extra effort, though cancellation can follow that check.

Cancellation requests a stop. A CPU loop needs to check the signal.
A blocking read may need a deadline or a close supported by the resource.
Use a [`WaitGroup`][wait] to know when all workers have finished.

[select]: ./27-select-and-timers.md#choosing-a-ready-case
[wait]: ./25-goroutines.md#waiting-for-several-tasks

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Explaining cancellation

`context.WithCancelCause` and `context.Cause` <sup>Go 1.20</sup> preserve
a specific error. The first cancellation that reaches a context sets its
cause. `Err` still gives the general reason.

```go
package main

import (
	"context"
	"errors"
	"fmt"
)

func main() {
	parent := context.Background()
	ctx, cancel := context.WithCancelCause(parent)
	limit := errors.New("limit reached")
	cancel(limit)
	<-ctx.Done()
	fmt.Println(ctx.Err())                            // => context canceled
	fmt.Println(errors.Is(context.Cause(ctx), limit)) // => true
	fmt.Println(parent.Err())                         // => <nil>
}
```

`WithTimeoutCause` and `WithDeadlineCause` <sup>Go 1.21</sup> set the
supplied cause when their deadline expires. Calling their cancel function
early does not install that cause.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Request-scoped data

Use `context.WithValue` for metadata that follows a request, such as a
trace ID. Define a private, comparable key type to avoid collisions.
Provide a typed helper that checks the [type assertion][assertion] on
retrieval. Pass ordinary inputs and optional settings explicitly.

Values can stay reachable throughout the request. A mutable map stored
in a shared context still needs [synchronization](./30-synchronization.md)
if callers can update it concurrently.

[assertion]: ./15-interfaces-and-method-sets.md#type-assertions-and-switches

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [27. Select and timers](./27-select-and-timers.md) ·
[Contents](./README.md#contents) ·
[29. Concurrent pipelines](./29-concurrent-pipelines.md) →
