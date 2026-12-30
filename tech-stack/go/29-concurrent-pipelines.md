<a id='top'></a>

## Concurrent pipelines

A **pipeline** connects stages through channels. A fixed pool of workers
can process independent inputs concurrently while limiting how many jobs
run at once.

### Following a job

```text
                     +-- worker --+
producer --> jobs ---+            +--> results --> collector
                     +-- worker --+
```

- **Fan-out** distributes work across receivers. Each job goes to one
  worker reading from `jobs`.
- **Fan-in** combines results. Both workers send to `results`.
- The producer closes `jobs`. A coordinator waits for all senders before
  closing `results`. Neither worker knows which will send last.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Bounding the work

Two workers count newline characters in chunks of text. The collector
only needs the sum, so the order of the results is irrelevant.

```go
package main

import (
	"context"
	"fmt"
	"strings"
	"sync"
)

func newlines(ctx context.Context, chunks []string) (int, error) {
	jobs := make(chan string)
	results := make(chan int)

	var stages sync.WaitGroup
	stages.Go(func() {
		defer close(jobs)
		for _, text := range chunks {
			select {
			case jobs <- text:
			case <-ctx.Done():
				return
			}
		}
	})

	for range 2 {
		stages.Go(func() {
			for text := range jobs {
				if ctx.Err() != nil {
					return
				}
				n := strings.Count(text, "\n")
				select {
				case results <- n:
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
	chunks := []string{"a\nb\n", "c", "d\n"}
	ctx := context.Background()
	fmt.Println(newlines(ctx, chunks)) // => 3 <nil>

	child, cancel := context.WithCancel(ctx)
	cancel()
	<-child.Done()
	fmt.Println(newlines(child, chunks)) // => 0 context canceled
}
```

[`WaitGroup.Go`](./25-goroutines.md#waiting-for-several-tasks)
<sup>Go 1.25</sup> starts and tracks the producer and workers. The caller
drains `results` while the coordinator waits. Waiting in the caller before
receiving would deadlock on the first unbuffered result send.

A simple loop is cheaper for a few short strings. A pool makes sense when
each job can justify the scheduling cost or when a service needs a limit
on simultaneous requests.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Stopping partway through

The producer can abandon a blocked send on cancellation and always closes
`jobs` on exit. That close releases workers waiting in `range`. Workers
also check cancellation before counting and while sending results. A
blocking job needs its own way to observe [cancellation][ctx].

The collector waits for `results` to close and discards a partial total on
failure. After `newlines` returns, the caller can reuse the input slice.

For a first-match search, cancel a child context when a result qualifies
and let every stage finish. A worker can use [`WithCancelCause`][cause] to
signal a failure to its peers. Define whether callers get partial results.

[ctx]: ./28-context-and-cancellation.md
[cause]: ./28-context-and-cancellation.md#explaining-cancellation

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a limit

| Change | Benefit | Cost |
|---|---|---|
| Add workers | Overlap operations | More stacks, requests and contention |
| Buffer a channel | Absorb bursts | More queued data and delay |
| Batch jobs | Fewer handoffs | Longer wait for the first result |
| Attach input indices | Restore order | Store results that finish early |

Unbuffered channels apply **backpressure**. When both workers are busy,
the producer waits. This bounds work in flight, though the input slice
still holds every chunk. A [streaming reader](./23-files-and-streams.md)
can avoid retaining the entire input.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [28. Context and cancellation](./28-context-and-cancellation.md) ·
[Contents](./README.md#contents) ·
[30. Synchronization](./30-synchronization.md) →
