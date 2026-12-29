<a id="readme-top"></a>

## Concurrent pipelines

One counter sends orders to two packers. Each packer counts
the boxes it needs. A final stage adds the counts. We want a
limit on the number of active packers and a way to stop if the
customer cancels the shipment.

### Following one order

```text
                          +-- packer --+
orders --> jobs channel --+            +--> results channel --> total
                          +-- packer --+
```

- **Fan-out** means several workers read from the same input.
  One worker receives each job.
- **Fan-in** means we combine their results. Here both workers
  send to one channel.
- The producer closes `jobs`. A coordinator waits for both
  workers and then closes `results`. Neither worker knows on
  its own which send will be the last.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Bounding the work

The input holds positive order sizes. We pack orders separately,
so an order of seven cups and one of five take three boxes.
The two workers are enough to show the handoffs.

`packers.go`

```go
package main

import (
	"context"
	"fmt"
	"sync"
)

func boxes(ctx context.Context, orders []int) (int, error) {
	jobs := make(chan int)
	results := make(chan int)

	var stages sync.WaitGroup
	stages.Go(func() {
		defer close(jobs)
		for _, n := range orders {
			select {
			case jobs <- n:
			case <-ctx.Done():
				return
			}
		}
	})

	for range 2 {
		stages.Go(func() {
			for n := range jobs {
				count := 1 + (n-1)/6
				select {
				case results <- count:
				case <-ctx.Done():
					return
				}
			}
		})
	}

	go func() {
		stages.Wait()
		close(results)
	}()

	total := 0
	for n := range results {
		total += n
	}
	if err := ctx.Err(); err != nil {
		return 0, err
	}
	return total, nil
}

func main() {
	orders := []int{7, 5, 12}
	ctx := context.Background()
	fmt.Println(boxes(ctx, orders)) // => 5 <nil>

	child, cancel := context.WithCancel(ctx)
	cancel()
	fmt.Println(boxes(child, orders)) // => 0 context canceled
}
```

The producer and workers belong to the same [WaitGroup](./25-goroutines.md).
The caller drains `results` while they run. Moving `stages.Wait()`
above the receiving loop would deadlock as soon as a worker
tried to send its first result.

This calculation is deliberately small. A single loop is a
better choice for counting a few boxes. Use a pool when each
job has enough work to justify scheduling it, or when we need
to limit concurrent calls to a service.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stopping partway through

<details>
<summary><strong>Under the hood</strong> · Why can the workers wait on <code>jobs</code> without a <code>select</code>?</summary>

Only the producer can keep `jobs` open. It checks cancellation
on each send and closes the channel on every return. Once it's
closed and drained, every worker waiting for another job can
leave its loop. A worker already sending a result has its own
cancellation case.

The collector waits for the close even on cancellation, then
discards any partial total. The input can be reused as soon as
`boxes` returns. If a job itself can block, it must also accept
the [context](./28-context-and-cancellation.md) or have another way to finish.

</details>

If the collector only needs the first match, derive a child
context, cancel it on that match and let the stages finish.
A worker that encounters an error can use
[WithCancelCause](./28-context-and-cancellation.md#explaining-cancellation) to signal its
peers and preserve the reason. Decide whether callers ever get
a partial answer.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a limit

| Change | Benefit | Cost |
|---|---|---|
| Add workers | Overlap more independent operations. | More outstanding requests, stacks and contention. |
| Buffer the channels | Absorb short bursts. | More queued data and longer waits behind it. |
| Send several orders at once | Fewer handoffs per item. | More delay before the first result. |
| Tag jobs with their input index | Restore input order even when completion order varies. | Store completed results until earlier ones arrive. |

Unbuffered channels apply **backpressure**. The producer waits
when both workers are busy. This bounds work in flight, while
the input slice still holds every original order. A streaming
[reader](./23-files-and-streams.md) can avoid keeping the whole input in memory.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [28. Context and cancellation](./28-context-and-cancellation.md) · [Contents](./README.md#contents) · [30. Synchronization](./30-synchronization.md) →
