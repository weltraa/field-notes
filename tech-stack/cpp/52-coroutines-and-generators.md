<a id='top'></a>

## Coroutines and generators

A **coroutine** <sup>C++20</sup> can suspend execution and resume later.
A **generator** uses that ability to produce values on demand. The caller
decides when to ask for the next value.

### Yielding a sequence

`std::generator<T>` <sup>C++23</sup> is a synchronous, single-pass input
range. Calling the function prepares the generator. Iteration starts
execution of its body.

```cpp
#include <algorithm>
#include <generator>
#include <print>

std::generator<unsigned> chunk_sizes(unsigned remaining)
{
    constexpr unsigned limit = 6;
    while (remaining != 0) {
        const auto size = std::min(remaining, limit);
        remaining -= size;
        co_yield size;
    }
}

int main()
{
    for (const auto size : chunk_sizes(14)) {
        std::println("{}", size);
    }
    // => 6
    // => 6
    // => 2
}
```

At the first `co_yield` the caller receives `6` and `remaining` is `8`.
Advancing resumes just after that yield. A `break` can skip the remaining
work. Calling `chunk_sizes(0)` produces an empty range.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Coroutine operations

| Keyword | Purpose |
|---|---|
| `co_yield` | Offer a value and, in a generator, suspend execution. |
| `co_return` | Finish the coroutine, optionally providing a result. |
| `co_await` | Check readiness and let an awaitable arrange suspension. |

The promise type, usually the return type's nested `promise_type`,
controls results, exceptions and suspension. A `std::generator` can
use `co_return;` to finish early. Its promise disallows ordinary
`co_await` expressions. Asynchronous I/O needs a type
and an operation that arrange resumption. None of these keywords starts
a thread automatically.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Lifetimes across a pause

The **coroutine frame** holds the resume position and state needed across
a suspension. A `std::coroutine_handle` can refer to the frame. The
generator owns the suspended computation and destroys the frame and its
remaining live objects on cleanup.

- A value parameter such as `remaining` is stored in the frame. A reference
  still borrows its object. A temporary can expire before iteration starts.
- A yielded reference or [view](./16-strings-and-string-views.md) may
  expire on the next advance. Copy the underlying value if needed later.
- A held lock remains held during suspension. Release it before yielding.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a producer

| Need | Starting point |
|---|---|
| Select or transform existing elements | A [view](./39-ranges-and-views.md) |
| Produce values from stateful logic or nested loops | `std::generator<T>` |
| Revisit results or index them | An owning container such as `std::vector` |

Call the generator function again for a new traversal. Generating values
as needed saves space for intermediate results, but allocating a frame
and resuming it can cost time. If only the number of chunks matters,
[calculate it directly](./01-program-structure.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [51. Atomics and the memory model](./51-atomics-and-the-memory-model.md) ·
[Contents](./README.md#contents) ·
[53. Undefined behavior and portability][next] →

[next]: ./53-undefined-behavior-and-portability.md
