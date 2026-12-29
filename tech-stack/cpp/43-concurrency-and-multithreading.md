<a id="readme-top"></a>

## Concurrency and multithreading

Two tasks are **concurrent** if they can make progress over the
same period. They run **in parallel** when they actually execute
at the same time. A useful first question is what each task can
finish without waiting for another.

### Choosing a tool

| What do we need? | Start with |
|---|---|
| A task that returns one result | `std::async` and `std::future` from `<future>` |
| A worker with a bounded lifetime | `std::jthread` from `<thread>` |
| Cooperative cancellation | `std::stop_token` from `<stop_token>` |
| Exclusive access to shared state | `std::mutex` and `std::scoped_lock` from `<mutex>` |
| Sleep until a condition may be true | `std::condition_variable` from `<condition_variable>` |
| Wait for a fixed group to finish once | `std::latch` from `<latch>` |
| Meet repeatedly at the end of each phase | `std::barrier` from `<barrier>` |

A **data race** occurs when threads perform conflicting operations
on the same memory location, at least one is non-atomic and neither
operation happens before the other. The behavior is undefined.
Giving each task its own result often removes the need for a lock.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Independent work and one result

Two counters recorded the sizes of their orders. We want the
number of orders with at least three items. Each half can answer
the same question independently.

`large_orders.cpp`

```cpp
#include <algorithm>
#include <array>
#include <future>
#include <print>
#include <span>

auto count_large(std::span<const int> sizes)
{
    return std::ranges::count_if(sizes, [](int size) { return size >= 3; });
}

int main()
{
    constexpr std::array sizes{2, 4, 3, 1, 5, 1};
    const std::span<const int> orders{sizes};
    const auto middle = orders.size() / 2;

    auto first = std::async(std::launch::async, count_large, orders.first(middle));
    const auto second = count_large(orders.subspan(middle));

    std::println("{}", first.get() + second); // => 3
}
```

The worker receives a copy of the [span](./14-arrays-and-spans.md).
The array stays alive until both calls finish. Only the final
addition needs both results. We can test `count_large` on its own
without creating any threads.

<details>
<summary><strong>Under the hood</strong> · What does <code>get()</code> wait for?</summary>

The worker stores a result or an exception in a shared state.
`get()` waits for that state to be ready, then returns the result
or rethrows the exception. A `std::future` gives us that result
once. Without an explicit launch policy, the implementation may
defer the work until a waiting call.

Keep the future. If we discard the last future for a running
`std::async` task, its destructor can wait for completion at the end
of the statement. Two launches written that way can run one after
the other.

</details>

Six comparisons are much cheaper than starting a thread on a
typical machine. This small input makes the split easy to check.
For real workloads, measure the sequential version first and group
enough work into each task to justify scheduling it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Worker lifetime and cancellation

A joinable `std::jthread` requests a stop and joins when destroyed.
A stop request is a signal the worker must observe. Here the worker
also has a natural stopping point.

`stop_worker.cpp`

```cpp
#include <print>
#include <stop_token>
#include <thread>

int main()
{
    unsigned completed{};
    {
        std::jthread worker{[&completed](std::stop_token stop) {
            while (completed < 100 && !stop.stop_requested()) {
                ++completed;
            }
        }};
        worker.request_stop();
    }
    std::println("{}", completed <= 100); // => true
}
```

Only the worker updates `completed`. The main thread waits until
the worker's scope ends before reading it. The exact count depends
on scheduling. A stop request alone can't interrupt an arbitrary
blocking operation. A joinable `std::thread` also needs an explicit
plan for joining, or its destructor calls `std::terminate`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sharing mutable state

Two workers can both see `!queue.empty()` just before one takes
the last job. Even if each call locks the queue, another worker
can act **between calls**. Offer a single `try_pop()` operation that
checks and removes under one lock. It can return a
[`std::optional<Job>`](./36-optional-variant-and-any.md) by value.

- Let the public operation acquire the lock once. A private helper
  that requires the lock can reuse it. Trying to lock a `std::mutex`
  already held by the same thread has undefined behavior.
- Give the lock a name, as in `std::scoped_lock guard{mutex};`.
  An unnamed temporary would release the mutex at the semicolon.
- For a condition variable, use `std::unique_lock lock{mutex};` and
  `ready.wait(lock, [&] { return closed || !queue.empty(); });`.
  The wait releases the lock while sleeping and reacquires it before
  rechecking the predicate.
- Move a job out of the queue, release the lock, then process it.
  Slow work inside the critical section makes every worker wait.

**What if a callback uses the same queue?** An
[observer](./28-lambdas-and-function-objects.md#notifying-an-observer)
can call `try_pop()` again before the first call returns. This is
**reentrancy** and can happen on one thread. Finish updating the
shared state under the lock, then release it before calling the
observer. Document which thread runs the callback and whether
two notifications can overlap.

For a single independent counter, see
[atomics and the memory model](./44-atomics-and-memory-model.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [42. Time and chrono](./42-time-and-chrono.md) · [Contents](./README.md#contents) · [44. Atomics and the memory model](./44-atomics-and-memory-model.md) →
