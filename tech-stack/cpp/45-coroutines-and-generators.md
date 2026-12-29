<a id="readme-top"></a>

## Coroutines and generators

A **coroutine** can suspend, remember where it stopped and resume
later. A generator uses this ability to deliver one value at a time.
The caller decides whether to ask for the next one.

### Yielding a sequence

Suppose a shipment contains fourteen cups and each box holds six.
We want to print the contents of each box as we fill it.

`fill_boxes.cpp`

```cpp
#include <algorithm>
#include <generator>
#include <print>

std::generator<unsigned> fill_boxes(unsigned remaining)
{
    constexpr unsigned capacity = 6;
    while (remaining != 0) {
        const auto packed = std::min(remaining, capacity);
        remaining -= packed;
        co_yield packed;
    }
}

int main()
{
    for (const auto count : fill_boxes(14)) {
        std::println("{}", count);
    }
    // => 6
    // => 6
    // => 2
}
```

| Caller action | What the generator does |
|---|---|
| Call `fill_boxes(14)` | Prepare a generator. Its body hasn't run yet. |
| Ask for the first value | Pack six, remember eight remain and suspend. |
| Advance once | Pack six and suspend with two remaining. |
| Advance again | Yield the last two. |
| Advance after that | Reach the end, so the loop stops. |

If we `break` after the first box, the rest of the loop body in the
generator never needs to run. Calling `fill_boxes(0)` produces an
empty range.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading the coroutine keywords

| Keyword | Job |
|---|---|
| `co_yield value` | Offer a value to the consumer. A generator suspends here. |
| `co_return` | Finish a coroutine. A generator can use it to stop early. |
| `co_await operation` | Ask an awaitable whether the result is ready and how to resume if it isn't. |

The return type determines which operations are supported.
`std::generator` is a **synchronous** input range. It supports
`co_yield`, but we can't use an ordinary `co_await` in its body.
For asynchronous I/O, we need a coroutine type and an operation
that know how to arrange resumption. No keyword automatically
creates a thread.

<details>
<summary><strong>Under the hood</strong> · Where did the local variables go?</summary>

The compiler arranges storage for the state that must survive a
suspension, including the resume position and live local variables.
This storage is called the **coroutine frame**. The generator owns
the suspended computation. Destroying it cleans up the frame and
the objects still alive inside it.

For a custom coroutine, the return type's `promise_type` controls
results, exceptions and suspension. A `std::coroutine_handle` can
refer to that frame. Most producers of simple sequences only need
`std::generator`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Lifetimes across a pause

- `remaining` is passed by value. The suspended computation keeps
  its own count.
- A reference parameter still borrows its object. Calling a lazy
  coroutine with a temporary can leave a dangling reference before
  the first iteration. Accept an owning value if the producer needs
  to keep it.
- A yielded reference or [view](./15-strings-and-string-views.md)
  may expire when iteration advances. Copy the value if it must
  outlive its source.
- A lock held across a suspension stays held. Finish the protected
  work and release the lock before yielding.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a producer

| Need | Good starting point |
|---|---|
| Filter or transform an existing collection | A [range adaptor](./34-ranges-and-views.md) |
| Produce values from stateful logic or nested loops | `std::generator<T>` |
| Revisit results or jump to an index | An owning container such as `std::vector<T>` |

A generator is single-pass. Call the function again for a fresh
sequence. For this shipment it keeps a small running state and
avoids storing all the box counts. Frame allocation and resumption
can still cost time. For a simple calculation such as the
[number of boxes](./1-program-structure.md), compute the answer
directly if the individual counts aren't needed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [44. Atomics and the memory model](./44-atomics-and-memory-model.md) · [Contents](./README.md#contents) · [46. Undefined behavior and portability](./46-undefined-behavior-and-portability.md) →
