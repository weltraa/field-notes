<a id='top'></a>

## Concurrency and multithreading

Tasks are **concurrent** when they make progress over overlapping periods.
They run **in parallel** when they execute simultaneously. Start by
identifying which inputs can be read independently.

### Choosing a tool

| Facility | Purpose |
|---|---|
| `std::async` and `std::future` <sup>C++11</sup> | Return one result. |
| `std::jthread` <sup>C++20</sup> | Join a worker on destruction. |
| `std::stop_token` <sup>C++20</sup> | Observe a stop request. |
| `std::mutex` <sup>C++11</sup> | Protect shared state. |
| `std::scoped_lock` <sup>C++17</sup> | Own one or more locks in a scope. |
| `std::condition_variable` <sup>C++11</sup> | Wait for a condition. |
| `std::latch` <sup>C++20</sup> | Wait for a count to reach zero once. |
| `std::barrier` <sup>C++20</sup> | Synchronize repeated phases. |

A **data race** occurs when two threads perform conflicting actions,
at least one is non-atomic and neither happens before the other.
A write conflicts with a read or write of the same memory location.
A race of this kind has
[undefined behavior](./53-undefined-behavior-and-portability.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Independent work and one result

Share read-only input and combine each worker's result. The function
that counts matches can also be tested in a single thread.

```cpp
#include <algorithm>
#include <array>
#include <future>
#include <print>
#include <span>

auto count_positive(std::span<const int> values)
{
    return std::ranges::count_if(values, [](int n) { return n > 0; });
}

int main()
{
    constexpr std::array data{2, -4, 3, 0, 5, -1};
    const std::span<const int> values{data};
    const auto mid = values.size() / 2;

    auto left = std::async(std::launch::async, count_positive,
                           values.first(mid));
    const auto right = count_positive(values.subspan(mid));
    std::println("{}", left.get() + right); // => 3
}
```

The task gets a copy of the [span](./15-arrays-and-spans.md). Its array
stays alive until both calculations finish. `get()` waits for the shared
state, returns the result or rethrows the exception, and consumes the
future. With the default launch policy, work may be deferred until a wait.

Keep the future. Discarding the last future for a running `std::async`
task can block until completion and serialize successive launches. Measure
the sequential version first. Starting a thread typically costs more than
the six comparisons here.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Worker lifetime and cancellation

A joinable `std::jthread` requests a stop and joins when destroyed. The
worker must observe the request. It cannot interrupt arbitrary blocking
operations.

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

Scheduling determines the count. Only the worker writes to it and the
caller reads it after the join. Destroying a joinable
`std::thread` <sup>C++11</sup> calls `std::terminate`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sharing mutable state

Separate calls to `empty()` and `pop()` leave time for another worker
to take the last item, even when each call acquires a lock. Offer one
operation that checks and removes under the same lock.

```cpp
#include <mutex>
#include <optional>
#include <queue>

class Queue {
    std::mutex mutex_;
    std::queue<int> items_;

public:
    void push(int n)
    {
        std::scoped_lock guard{mutex_};
        items_.push(n);
    }

    std::optional<int> try_pop()
    {
        std::scoped_lock guard{mutex_};
        if (items_.empty()) {
            return std::nullopt;
        }
        const int n = items_.front();
        items_.pop();
        return n;
    }
};

int main()
{
    Queue queue;
    queue.push(5);
    return queue.try_pop() == 5 && !queue.try_pop() ? 0 : 1;
}
```

- Name the lock. An unnamed temporary would unlock at the semicolon.
  Relocking a `std::mutex` already owned by the same thread is undefined.
- For a blocking queue, use `std::unique_lock lock{mutex_};` and
  `ready.wait(lock, [&] { return closed || !items_.empty(); });`.
  The wait releases the lock while sleeping and reacquires it before
  retesting the predicate. Notify waiters after changing the state.
- Release the lock before processing an item or calling an [observer][obs].
  A callback can reenter the same queue even on one thread. Document
  which thread calls it and whether notifications can overlap.

[obs]: ./32-lambdas-and-function-objects.md#notifying-an-observer

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [49. Time and chrono](./49-time-and-chrono.md) ·
[Contents](./README.md#contents) ·
[51. Atomics and the memory model](./51-atomics-and-the-memory-model.md) →
