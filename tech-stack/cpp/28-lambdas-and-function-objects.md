<a id="readme-top"></a>

## Lambdas and function objects

A **lambda expression** creates an object we can call like a
function. It can remember the values it needs. This lets us pass a
rule to an algorithm and reuse the same rule later.

### Building a predicate

A *predicate* answers a yes-or-no question. Suppose we want to
count drinks priced at or below a customer's budget.

`budget.cpp`

```cpp
#include <algorithm>
#include <array>
#include <print>

constexpr auto within_budget(int limit)
{
    return [limit](int price) { return price <= limit; };
}

int main()
{
    constexpr std::array prices{180, 320, 250, 400};
    constexpr auto affordable = within_budget(250);

    std::println("{}", affordable(240)); // => true
    std::println("{}", std::ranges::count_if(prices, affordable)); // => 2
}
```

Read `[limit](int price) { return price <= limit; }` in three parts.

1. `[limit]` keeps a copy of the budget.
2. `(int price)` receives a price each time we call the object.
3. The body compares the two and returns a `bool`.

Fixing one input now and supplying another later is **partial
application**. We can also use `std::bind_front` or `std::bind_back`
from `<functional>` to fix arguments of an existing function.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a capture

| Capture | What does the lambda keep? |
|---|---|
| `[]` | No captured local state. |
| `[limit]` | A copy of `limit` taken when we create the lambda. |
| `[&total]` | Access to the original `total`. It must stay alive while we use it. |
| `[limit, &total]` | A snapshot of the limit and access to the live total. |
| `[data = std::move(items)]` | A member initialized from the moved argument. |
| `[this]` | Access to the current object via its pointer. |
| `[*this]` | A copy of the current object. |

A reference capture in `within_budget` would outlive the parameter
as soon as the function returned. Capturing the integer by value
keeps the predicate independent of that call.

Capturing a whole vector by value copies its elements. Copying
the resulting lambda can copy those elements again. Capture
only the data the rule needs. If the lambda should own a vector
we're finished with, `[items = std::move(items)]` transfers it.

**What does `mutable` change?** A lambda such as
`[n = 0]() mutable { return ++n; }` can change its own copy of `n`.
Each copy of that callable has its own counter. Algorithms may copy
callables, so use a [fold](./33-algorithms.md) to compute a total.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a callable

A **function object** is an object we can invoke with parentheses.
A named class with `operator()` also works. Use one when a rule needs
a public name, several operations or more involved initialization.

| Need | Tool |
|---|---|
| A small local rule | A lambda stored with `auto` |
| Different argument types | A generic lambda, such as `[](std::integral auto n) { return n > 0; }` with `<concepts>` |
| A fixed comparison | `std::less<>{}` from `<functional>` |
| A replaceable, copyable callback | `std::function<bool(int)>` |
| A callback that can own move-only state | `std::move_only_function<bool(int)>` |

**Can we reuse an existing comparison?** With `<functional>`,
`std::bind_back(std::less_equal<>{}, 250)` fixes the last argument
of the comparison. The resulting callable asks whether a price is
at most 250, just like `within_budget(250)`. Fixing some arguments
to make a new callable is called *partial application*.

<details>
<summary><strong>Under the hood</strong> · Where is the budget stored?</summary>

The compiler gives the lambda a unique class type called a
**closure type**. Its object stores the copied `limit`. The call
`affordable(240)` invokes its `operator()`.

Passing the closure directly to an algorithm keeps the concrete
type visible, which can help the compiler inline the comparison.
A wrapper like `std::function` hides that type. It can add an
indirect call and may allocate storage for its target.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Notifying an observer

An **observer** asks to hear about an event. A pickup desk can
send the ticket number to a callback without knowing whether the
caller displays it, logs it or sends a message.

`next_ticket.cpp`

```cpp
#include <functional>
#include <iostream>
#include <utility>

class PickupDesk {
public:
    using Observer = std::move_only_function<void(int)>;

    void on_next_ready(Observer observer)
    {
        next_ = std::move(observer);
    }

    void mark_ready(int ticket)
    {
        if (auto notify = std::exchange(next_, {})) {
            notify(ticket);
        }
    }

private:
    Observer next_;
};

int main()
{
    PickupDesk desk;
    desk.on_next_ready([](int ticket) { std::cout << ticket << '\n'; });

    desk.mark_ready(41); // => 41
    desk.mark_ready(42);
}
```

The desk keeps at most one callback. Registering another replaces
it. Passing `nullptr` cancels it. The wrapper accepts a lambda that
owns a [unique pointer](./24-smart-pointers-and-ownership.md). Anything
captured by reference must still outlive its use.

**Why does only `41` appear?** `std::exchange` takes the callback
and leaves the slot empty **before** calling it. The callback can
register another observer for the next ticket, even while handling
this one. The `if` skips the call for `42`. Invoking an empty
`std::move_only_function` has undefined behavior.

Here notifications run immediately on the caller's thread. Sharing
the desk between threads would need [synchronization](./43-concurrency-and-multithreading.md#sharing-mutable-state).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [27. Type traits and metaprogramming](./27-type-traits-and-metaprogramming.md) · [Contents](./README.md#contents) · [29. Sequence containers](./29-sequence-containers.md) →
