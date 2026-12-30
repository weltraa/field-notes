<a id='top'></a>

## Concurrency

Tasks are **concurrent** when they can make progress during overlapping
periods. They run in **parallel** when they execute at the same instant.

| Goal | Tool |
|---|---|
| Overlap independent I/O operations | `Thread` |
| Hand work to another thread | `Queue` |
| Protect a shared update | `Mutex` |
| Suspend and resume a task explicitly | `Fiber` |
| Run isolated Ruby computations in parallel | `Ractor` or processes |

### Threads and queues

`Thread.new` starts a thread that runs the given block. The creating
thread can continue working until it needs the result.

```ruby
jobs = Queue.new
worker = Thread.new { jobs.pop.sum }

jobs << [2, 3, 5]
p worker.value # => 10
```

`Queue#pop` waits for an item when the queue is empty. The main thread
supplies an array with `<<`. Waiting for the result before sending the
array would leave each thread waiting for the other, a **deadlock**.

- `worker.join` waits for completion. `worker.value` also returns the
  block's result. Both can propagate an exception raised in the worker.
- The queue coordinates access to its entries. Both threads can still
  hold the same [mutable array](./04-identity-and-mutability.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Shared state

A **race condition** occurs when the outcome depends on the timing of
operations. If two threads read the same counter before either writes
its result, one update can overwrite the other.

```ruby
total = 0
lock = Mutex.new

workers = [2, 3, 5].map do |n|
  Thread.new { lock.synchronize { total += n } }
end

workers.each(&:join)
p total # => 10
```

All three threads use the **same mutex**. Only one at a time can run
the read, addition and write inside `synchronize`. The lock is released
even if the block raises an exception.

**CRuby** uses a Global VM Lock (GVL) per Ractor. Within one Ractor,
one thread at a time executes Ruby code. A thread waiting on I/O can
release the GVL. A sequence of application operations can still be
interrupted, so shared updates may need a mutex.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Fibers

A `Fiber` can suspend a computation while keeping its local variables
and the point where execution stopped.

```ruby
task = Fiber.new do
  n = Fiber.yield(:ready)
  n * 2
end

p task.resume    # => :ready
p task.resume(4) # => 8
p task.alive?    # => false
```

The first `resume` runs until `Fiber.yield` suspends the fiber and
passes `:ready` to the caller. The second sends `4` back into the
fiber as the result of `Fiber.yield`. The block returns `8` and the
fiber finishes. Another `resume` would raise `FiberError`.

`Fiber.schedule` <sup>Ruby 3.0</sup> delegates a nonblocking fiber to
the current thread's scheduler. An installed scheduler can switch
fibers while one waits for a supported I/O operation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Ractors

A `Ractor` <sup>Ruby 3.0</sup> isolates execution and restricts which
objects can be shared. In **CRuby**, Ractors can execute Ruby code
on different cores. The API is experimental in Ruby 4.1.

```ruby
worker = Ractor.new { Ractor.receive.reverse! }
nums = [2, 3, 5]
worker.send(nums)

p worker.value  # => [5, 3, 2]
p nums          # => [2, 3, 5]
p worker.alive? # => false
```

`send` copies this mutable array. Reversing the copy leaves the
sender's array intact. Shareable objects can pass directly. With
`move: true`, the sender loses access to a moved object.

The block passed to `Ractor.new` can also read an outer local variable
<sup>Ruby 4.1</sup> if it is never reassigned and its value is shareable.

- `Ractor#value` <sup>Ruby 4.0</sup> waits for the final result.
  `Ractor#alive?` <sup>Ruby 4.1</sup> reports whether it is still running.
- A `Ractor::Port` <sup>Ruby 4.0</sup> provides a separate message queue.
  Only its creating Ractor can receive from that port.
- `Ractor.receive(timeout: 0)` <sup>Ruby 4.1</sup> checks the inbox
  without waiting. It returns `nil` if empty. Avoid sending `nil` when
  the receiver must distinguish a message from a timeout.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [23. Reflection and metaprogramming](./23-reflection-and-metaprogramming.md) ·
[Contents](./README.md#contents) ·
[25. Runtime and memory](./25-runtime-and-memory.md) →
