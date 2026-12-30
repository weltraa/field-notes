<a id='top'></a>

## Lambdas and function objects

A **function object** <sup>C++98</sup> supports call syntax through
`operator()`. A **lambda expression** <sup>C++11</sup> creates an object
of a unique, unnamed class called its *closure type*.

### Building a predicate

A **predicate** answers a yes-or-no question. A lambda can capture a
threshold once and test different values each time we call it.

```cpp
#include <algorithm>
#include <array>
#include <print>

auto at_most(int limit)
{
    return [limit](int n) { return n <= limit; };
}

int main()
{
    constexpr std::array nums{8, 2, 5, 9};
    const auto test = at_most(5);
    std::println("{}", test(5)); // => true
    std::println("{}", std::ranges::count_if(nums, test)); // => 2
}
```

`[limit]` stores a copy of the parameter in the closure. `(int n)`
receives a new argument on each call. A reference to `limit` would
dangle once `at_most` returned.

Fixing one input now and supplying another later is **partial
application**. In `<functional>`, `std::bind_front` <sup>C++20</sup>
fixes leading arguments and `std::bind_back` <sup>C++23</sup> fixes
trailing ones. For example, `std::bind_back(std::less_equal<>{}, 5)`
performs the same test on integers.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a capture

| Capture | What the closure keeps |
|---|---|
| `[]` | No captured local state. |
| `[limit]` | A copy taken when the closure is created. |
| `[&total]` | A reference to the original variable. |
| `[limit, &total]` | A copy of one variable and a reference to another. |
| `[this]` | A pointer to the current object. |
| `[*this]` <sup>C++17</sup> | A copy of the current object. |

An **init-capture** <sup>C++14</sup> such as `[data = std::move(nums)]`
can transfer a vector into the closure. Copying a vector into a lambda
copies its elements, and copying the closure can copy them again.

A capture by reference requires the original object to outlive its
use. The same lifetime rule applies to the object behind `[this]`.
A copied pointer or view still borrows the underlying data.

`[n = 0]() mutable { return ++n; }` changes its own copy of `n`.
Each copy of the closure has a separate counter. Algorithms can copy
callables, so use a [fold](./38-algorithms.md#comparing-by-a-field)
for a running total.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a callable

- For a standard comparison, use a function object from `<functional>`.
  `std::less<>{}` <sup>C++14</sup> deduces both operand types at the call.
- Keep a local lambda in `auto` when its concrete type can stay visible.
  This can help the compiler inline calls. A generic lambda
  <sup>C++14</sup> uses an `auto` parameter to accept different types.
- Define a named class with `operator()` for a reusable rule with
  several operations or more involved initialization.
- Use `std::function<R(Args...)>` <sup>C++11</sup> from `<functional>`
  for a replaceable, copyable callback. It hides the concrete type.
  A call can involve indirection, and storage may require allocation.
  Calling an empty wrapper throws `std::bad_function_call`.
- `std::move_only_function<R(Args...)>` <sup>C++23</sup> can hold a
  lambda that owns a [unique pointer](./28-smart-pointers-and-ownership.md).
  The wrapper can move but cannot be copied.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Notifying an observer

An **observer** registers a callback for an event. Specify when it runs,
whether registration replaces an earlier callback and how to cancel it.

```cpp
#include <functional>
#include <print>
#include <utility>

class Signal {
public:
    using Observer = std::move_only_function<void(int)>;

    void on_next(Observer observer)
    {
        next_ = std::move(observer);
    }

    void emit(int value)
    {
        if (auto notify = std::exchange(next_, {})) {
            notify(value);
        }
    }

private:
    Observer next_;
};

int main()
{
    Signal signal;
    signal.on_next([](int n) { std::println("{}", n); });
    signal.emit(3); // => 3
    signal.emit(4);
}
```

`on_next` replaces the pending observer. Passing `nullptr` cancels it.
`std::exchange` <sup>C++14</sup> empties the slot **before** invoking
the callback. The callback can register the next observer during the
call. The test protects against calling an empty
`std::move_only_function`, which would have undefined behavior.

The observer runs synchronously on the caller's thread. Keep borrowed
objects alive until the callback finishes. Concurrent registration and
notification require [synchronization](./50-concurrency-and-multithreading.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [31. Type traits and metaprogramming][previous] ·
[Contents](./README.md#contents) ·
[33. Sequence containers](./33-sequence-containers.md) →

[previous]: ./31-type-traits-and-metaprogramming.md
