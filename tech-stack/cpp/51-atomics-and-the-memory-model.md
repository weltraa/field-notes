<a id='top'></a>

## Atomics and the memory model

An operation on `std::atomic<T>` <sup>C++11</sup> is indivisible with
respect to other atomic operations on that object. The **memory order**
also affects what a thread can infer about accesses to other objects.

### Counting independent events

`fetch_add` reads the old value and updates it in one operation. Separate
atomic loads and stores could let two workers read the same old value
and overwrite one increment.

```cpp
#include <atomic>
#include <print>
#include <thread>

int main()
{
    std::atomic<unsigned> count{0};
    const auto increment = [&count] {
        for (int i = 0; i < 100; ++i) {
            count.fetch_add(1, std::memory_order_relaxed);
        }
    };

    {
        std::jthread first{increment};
        std::jthread second{increment};
    }
    std::println("{}", count.load(std::memory_order_relaxed)); // => 200
}
```

The counter publishes no other data. Both threads join before the final
load. If only the final total matters, each worker can also count locally
and [return its result][tasks] once.

[tasks]: ./50-concurrency-and-multithreading.md#independent-work-and-one-result

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a memory order

The names below take the prefix `std::memory_order_`.

| Order | Guarantee or use |
|---|---|
| `seq_cst` | Default. These operations participate in a single total order. |
| `relaxed` | Atomicity and modification order for this object. |
| `release` | Publish prior work through a store or read-modify-write. |
| `acquire` | Observe publication through a load or read-modify-write. |
| `acq_rel` | Both directions on a read-modify-write operation. |
| `consume` | Order dependent uses of a loaded value. Prefer `acquire`. |

Before weakening an order, identify which operations must still be
ordered. A [mutex](./50-concurrency-and-multithreading.md) is often
simpler for several fields that must change together.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Publishing a result

`wait` and `notify_one` <sup>C++20</sup> let a reader wait for a flag to
change. The writer publishes the text once and never changes it again.

```cpp
#include <atomic>
#include <print>
#include <string>
#include <thread>

int main()
{
    std::string text;
    std::atomic<bool> ready{false};

    std::jthread writer{[&text, &ready] {
        text = "done";
        ready.store(true, std::memory_order_release);
        ready.notify_one();
    }};

    ready.wait(false, std::memory_order_acquire);
    std::println("{}", text); // => done
}
```

The acquire operation sees the value written by the release store.
That synchronization makes the ordinary string write **happen before**
the read. `notify_one` can wake a waiter. The release and acquire
operations provide the ordering.

`wait(false, ...)` returns once it observes a different value, even if
the writer finished before the wait began. A quick change to `true`
and back to `false` can go unnoticed. Use a queue when every message
must be processed.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Updating under contention

- `exchange(next)` installs `next` and returns the old value.
- `compare_exchange_strong(old, next)` updates only on a match.
  On failure it stores the observed value in `old`.
- `compare_exchange_weak(old, next)` can fail spuriously. In a retry
  loop, recompute `next` from the updated `old` when necessary.
- `is_lock_free()` reports whether operations on this object are lock-free.

Even lock-free updates can cause cores to compete for the same cache
line. Unrelated counters on that line can interfere, an effect called
**false sharing**. Measure contention before adding padding or changing
memory orders.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [50. Concurrency and multithreading](./50-concurrency-and-multithreading.md) ·
[Contents](./README.md#contents) ·
[52. Coroutines and generators](./52-coroutines-and-generators.md) →
