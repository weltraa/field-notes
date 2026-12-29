<a id="readme-top"></a>

## Ranges and views

A **range** provides a beginning and an end. A **view** is a
lightweight range that can describe an operation such as selecting
items or reading a field. We can connect several operations with
`|` and decide when to request the values.

### Building a pipeline

Suppose we want the first two prices under 300 cents, with a
20-cent packing fee added to each. The price list should stay
unchanged.

`packed_prices.cpp`

```cpp
#include <array>
#include <print>
#include <ranges>
#include <vector>

int main()
{
    constexpr std::array prices{320, 180, 220, 150};

    auto packed = prices
        | std::views::filter([](int cents) { return cents < 300; })
        | std::views::transform([](int cents) { return cents + 20; })
        | std::views::take(2);

    const auto result = packed | std::ranges::to<std::vector>();
    std::println("{} {}", result[0], result[1]); // => 200 240
    std::println("{}", prices[1]); // => 180
}
```

| Stage | What reaches the next stage? |
|---|---|
| `filter` | Only prices that pass the test |
| `transform` | Each selected price with the fee added |
| `take(2)` | At most two results, in input order |
| `ranges::to` | A new container that owns the results |

The fixed input gives us two matches. With an unknown list, check
`result.size()` before indexing or iterate with a range-based `for`.
Moving `take` to the front would limit us to two **input** prices.
Only 180 would pass the test.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### When does the work happen?

Building `packed` stores the operations. Iteration triggers the
filtering and arithmetic. Use the view directly for one pass. Use `ranges::to`
to keep the results for repeated use or to return an independent
collection of these integers.

<details>
<summary><strong>Under the hood</strong> · Does the view remember the prices it computed?</summary>

A `transform_view` calls its transformation when an iterator is
dereferenced. Reading the same item twice can repeat the calculation.
A `filter_view` over a forward range can cache the position of the
first match to make later calls to `begin()` inexpensive. That cache
also explains why a filter view may need a non-`const` variable even
when it reads a constant array.

The pipeline requires no separate collection after each stage.
It can still inspect extra input as an iterator advances. Keep
the callbacks free of side effects so the answer doesn't depend
on the exact number of calls.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Ownership and lifetime

| Expression | What keeps the data alive? |
|---|---|
| `std::views::all(values)` for a named vector | A reference view borrows `values`. Its owner must keep it alive. |
| `std::views::all(std::vector{1, 2})` | An owning view holds the moved vector. |
| `std::views::iota(1, 4)` | The view describes the numbers 1, 2 and 3 without a backing array. |

Returning a view of a local vector by reference leaves the view
dangling. Capturing a local threshold by reference in a stored
lambda has the same problem. Capture a small threshold by value.
A container of [string views](./15-strings-and-string-views.md)
still borrows the characters, even after `ranges::to`.

A view can expose writable references. To read without changing
the source, start with a `const` collection or use `std::views::as_const`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### More ways to combine ranges

All these adaptors are in `std::views` from `<ranges>`.

| Adaptor | Use |
|---|---|
| `drop(n)` | Skip up to `n` elements. |
| `reverse` | Traverse a bidirectional range backward. |
| `enumerate` | Produce an index and an element together. |
| `zip(a, b)` | Read matching positions until the shorter range ends. |
| `chunk(n)` | Group consecutive items into batches of positive size `n`. |
| `slide(n)` | Visit overlapping windows of positive size `n`. |

An unbounded `iota(1)` needs a stopping condition. Put a limit on
the input before a filter if we must bound the work even when
nothing matches.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [33. Algorithms](./33-algorithms.md) · [Contents](./README.md#contents) · [35. Pairs, tuples and structured bindings](./35-pairs-tuples-and-structured-bindings.md) →
