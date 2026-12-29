<a id="readme-top"></a>

## Context and cancellation

A **context** carries a cancellation signal, an optional
deadline and values associated with one request. If a customer
leaves before an order is ready, the same signal can tell
several workers to stop.

### Passing a context

| Operation | Use |
|---|---|
| `context.Background()` | Start at the top of a command or test. |
| `r.Context()` | Continue the lifetime of an incoming [HTTP request](./24-json-and-http.md). |
| `context.TODO()` | Mark a place where the right parent still needs to be supplied. |
| `context.WithCancel(parent)` | Let the owner cancel a group of calls. |
| `context.WithDeadline(parent, t)` | Stop by a particular instant. |
| `context.WithTimeout(parent, d)` | Give work a duration starting now. |

Pass `ctx context.Context` first. Pass the current context
along to helpers. The same context is safe to share between
goroutines. Avoid storing it in a long-lived struct or passing
nil.

Canceling a parent cancels the children created above. Canceling
a child leaves its parent alone. A later deadline on the child
can't extend an earlier parent deadline.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Waiting for an order

`wait.go`

```go
package main

import (
	"context"
	"errors"
	"fmt"
)

func wait(ctx context.Context, orders <-chan int) (int, error) {
	select {
	case n, ok := <-orders:
		if !ok {
			return 0, errors.New("orders closed")
		}
		return n, nil
	case <-ctx.Done():
		return 0, ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 0)
	defer cancel()
	orders := make(chan int)
	_, err := wait(ctx, orders)
	fmt.Println(errors.Is(err, context.DeadlineExceeded)) // => true
}
```

A zero duration gives us an expired deadline for this example.
The channel has no sender, so only cancellation can win.
Normally we'd supply a budget such as `2*time.Second`.
Call the returned cancel function on every path, even after
success, to release resources promptly.

**What if both cases are ready?** Either can run. A [select](./27-select-and-timers.md)
doesn't prioritize cancellation. If starting extra work matters,
check `ctx.Err()` before the next unit too. A check alone can't
prevent cancellation immediately afterward.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Explaining cancellation

`cancel.go`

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
	soldOut := errors.New("tea sold out")
	cancel(soldOut)
	<-ctx.Done()
	fmt.Println(ctx.Err())                              // => context canceled
	fmt.Println(errors.Is(context.Cause(ctx), soldOut)) // => true
	fmt.Println(parent.Err())                           // => <nil>
}
```

`Done` is a channel that closes on cancellation. It can be nil
for a context that can never be canceled. `Err` reports the
general reason. `context.Cause` can preserve a specific error.
The first cancellation that reaches the context sets its cause.

<details>
<summary><strong>Under the hood</strong> · Has the worker finished when <code>cancel</code> returns?</summary>

Cancellation is a request. A CPU loop has to check the signal.
A plain blocking read won't wake up just because some context
was canceled. Pass the context to an operation that supports it
or arrange a deadline or close according to the resource's
contract. Use a [WaitGroup](./25-goroutines.md#waiting-for-several-tasks)
when we must know that work has finished.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Request-scoped data

Use `context.WithValue` for metadata that travels with a request,
such as a trace ID. Keep the key type private and comparable
to avoid collisions with other packages. Provide a typed helper
that checks the assertion on retrieval.

Pass ordinary inputs and optional settings explicitly. Values
stored in a context can stay reachable for the entire request.
Sharing a context doesn't make a mutable map inside it safe for
concurrent updates.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [27. Select and timers](./27-select-and-timers.md) · [Contents](./README.md#contents) · [29. Concurrent pipelines](./29-concurrent-pipelines.md) →
