<a id="readme-top"></a>

## Concurrency

Two tasks are **concurrent** when both can make progress before
either finishes. They run in **parallel** when they do work at
the same instant.

| I need to… | Start with |
|---|---|
| Wait for several independent requests | `Thread` |
| Pass jobs to a worker | `Queue` |
| Protect an update to shared state | `Mutex` |
| Pause and resume a task at a chosen point | `Fiber` |
| Run isolated Ruby computations in parallel | `Ractor` or separate processes |

### Threads and queues

A `Thread` can start working before we need its result. A `Queue`
lets us hand it a job without having to guess when it will be ready.

```ruby
# frozen_string_literal: true

jobs = Queue.new
worker = Thread.new { jobs.pop.sum }
jobs << [250, 150]
p worker.value # => 400
```

- `pop` waits if the queue is empty. `<<` adds an item.
- `worker.join` waits for the worker to finish.
  `worker.value` also gives us the block's result.
  Both can raise an exception from the worker.
- A queue protects the handoff. The array itself is still shared.
  Avoid modifying it after handing it to the worker.

Waiting for `worker.value` **before** adding the job would leave
each thread waiting for the other. This is a *deadlock*.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Shared state

Imagine two cashiers who both read a total of zero. One adds 250
and the other adds 150. If each writes back their own answer, we
lose a sale. This is a *race condition*.

```ruby
total = 0
lock = Mutex.new

cashiers = [250, 150].map do |price|
  Thread.new { lock.synchronize { total += price } }
end

cashiers.each(&:join)
p total # => 400
```

Every cashier uses the **same lock**. `synchronize` lets one
thread at a time read, add and write the total. It releases the
lock even if the block raises. Keep slow work, such as waiting for
the network, outside the block when possible.

<details>
<summary><strong>Under the hood</strong> · Does CRuby already have a lock?</summary>

CRuby uses a *Global VM Lock* (GVL) per Ractor. Within a Ractor,
one thread at a time executes Ruby code. A thread waiting on I/O
can release the GVL, letting another run. The GVL protects the
interpreter. Our application still has to decide which operations
must stay together, such as checking stock and reserving it.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Fibers

A `Fiber` lets us choose where to pause. It remembers its local
variables and the point where it stopped.

```ruby
order = Fiber.new do
  item = Fiber.yield('Which item?')
  "Packing #{item}"
end

p order.resume        # => "Which item?"
p order.resume('tea') # => "Packing tea"
p order.alive?        # => false
```

The first `resume` runs up to `Fiber.yield`. The second passes
`'tea'` back **as the result of that yield**. When the block
returns, the fiber is finished. Resuming it again raises `FiberError`.

`Fiber.schedule` <sup>Ruby 3.0</sup> asks the current thread's
scheduler to run a nonblocking fiber. It needs an installed
scheduler, which can switch tasks during supported I/O operations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Ractors

A `Ractor` <sup>Ruby 3.0</sup> has its own execution environment.
In CRuby, different Ractors can run Ruby code on different cores.
The API is still experimental in Ruby 4.1.

```ruby
calculator = Ractor.new { Ractor.receive.sum }
prices = [250, 150]
calculator.send(prices)
p calculator.value # => 400
p prices           # => [250, 150]
```

Here `send` passes a copy of the array to the receiving Ractor.
Shareable objects, such as integers, can be passed directly.
With `move: true`, the sender gives up access to a moved object.

- `Ractor#value` <sup>Ruby 4.0</sup> waits for the final result.
  Use `Ractor::Port` <sup>Ruby 4.0</sup> for a separate message queue.
- `Ractor.receive(timeout: 0)` <sup>Ruby 4.1</sup> checks for a
  message without waiting. It returns `nil` if the inbox is empty.
  Choose a different value for messages if that distinction matters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [17. Reflection and metaprogramming](./17-metaprogramming.md) · [Contents](./README.md#contents) · [19. Runtime and memory](./19-runtime-and-memory.md) →
