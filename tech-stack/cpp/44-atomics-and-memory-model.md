<a id="readme-top"></a>

## Atomics and the memory model

An **atomic operation** on an object is indivisible with respect
to other atomic operations on that object. A second question is
whether seeing a new value also lets us read **other data** safely.
The memory order tells us what we can assume.

### A counter with one job

Two workers each finish 100 items. We only care about the final
count. No other data depends on which worker finished first.

`item_count.cpp`

```cpp
#include <atomic>
#include <print>
#include <thread>

int main()
{
    std::atomic<unsigned> completed{0};
    const auto finish_batch = [&completed] {
        for (int i = 0; i < 100; ++i) {
            completed.fetch_add(1, std::memory_order_relaxed);
        }
    };

    {
        std::jthread first{finish_batch};
        std::jthread second{finish_batch};
    }

    std::println("{}", completed.load(std::memory_order_relaxed)); // => 200
}
```

`fetch_add` reads the old count and updates it as one operation.
An atomic load followed by an atomic store would allow two workers
to read the same count and overwrite one increment. Both workers
have joined before the final load.

If we only need the final total, each worker can count locally and
return one result. That avoids writing the same shared location
on every iteration.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a memory order

| Order | Typical use |
|---|---|
| `seq_cst` | Default. Sequentially consistent operations participate in one total order. A good starting point. |
| `relaxed` | Atomicity and a modification order for that object. Suitable for independent statistics. |
| `release` | Publish earlier work with a store or a read-modify-write operation. |
| `acquire` | Observe a publication with a load or a read-modify-write operation. |
| `acq_rel` | Both directions on a read-modify-write operation. |

The full names start with `std::memory_order_`. Use a weaker order
only when you can explain which operations still have to be ordered.
For several fields that must change together, a
[mutex](./43-concurrency-and-multithreading.md) is often simpler.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Publishing a result

One thread writes a receipt. Another can read it once a flag tells
it the receipt is complete. This example publishes **one** result
and never changes the text afterward.

`publish_receipt.cpp`

```cpp
#include <atomic>
#include <print>
#include <string>
#include <thread>

int main()
{
    std::string receipt;
    std::atomic<bool> ready{false};

    std::jthread writer{[&receipt, &ready] {
        receipt = "Paid";
        ready.store(true, std::memory_order_release);
        ready.notify_one();
    }};

    ready.wait(false, std::memory_order_acquire);
    std::println("{}", receipt); // => Paid
}
```

`wait(false, ...)` waits until it observes a value different from
`false`. If publication happened before the wait started, the
reader can proceed immediately.

<details>
<summary><strong>Under the hood</strong> · Why is an ordinary string safe here?</summary>

The writer finishes the string before its release store. The
reader's acquire operation sees the value from that store before
it reads the string. Together these steps establish a **happens-before**
relationship from the write to the read.

`notify_one` can wake a waiting thread. The release and acquire
operations provide the ordering. Replacing both with relaxed
operations would lose that guarantee.

</details>

Reusing a Boolean for repeated deliveries can miss a quick change
from `false` to `true` and back. Use a queue for messages the
consumer must process individually.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Updating under contention

| Operation | What it does |
|---|---|
| `value.exchange(next)` | Install `next` and return the previous value. |
| `value.compare_exchange_strong(old, next)` | Update only if the comparison with `old` succeeds. On failure, put the observed value in `old`. |
| `value.compare_exchange_weak(old, next)` | May also fail spuriously. Often used in a retry loop that recomputes `next`. |
| `value.is_lock_free()` | Report whether operations on this atomic object are lock-free. |

Lock-free operations still have costs. Cores updating the same cache
line can spend time transferring writes between them. Even unrelated
counters on that line can interfere, an effect called **false sharing**.
Measure contention before changing memory orders or adding padding.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [43. Concurrency and multithreading](./43-concurrency-and-multithreading.md) · [Contents](./README.md#contents) · [45. Coroutines and generators](./45-coroutines-and-generators.md) →
