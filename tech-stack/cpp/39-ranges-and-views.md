<a id='top'></a>

## Ranges and views

A **range** <sup>C++20</sup> provides a beginning and an end. A
**view** is a range that is cheap to move and can represent a
transformation or selection. Use `|` to combine range adaptors.

### Building a pipeline

Use `std::views` from `<ranges>` to describe a computation. Convert the
result into a container with `std::ranges::to` <sup>C++23</sup> when
the output needs independent storage.

```cpp
#include <array>
#include <print>
#include <ranges>
#include <vector>

int main()
{
    constexpr std::array nums{5, 2, 4, 6};

    auto squares = nums
        | std::views::filter([](int n) { return n % 2 == 0; })
        | std::views::transform([](int n) { return n * n; })
        | std::views::take(2);

    const auto result = squares | std::ranges::to<std::vector>();
    for (const int value : result) {
        std::println("{}", value);
        // => 4
        // => 16
    }
}
```

`filter` selects even numbers, `transform` squares them and `take(2)`
limits the output to two results. Moving `take(2)` to the front
would inspect only `5` and `2` and yield just `4`. A range can have
fewer than two matches, so check its size before indexing a saved result.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### When does the work happen?

Building this pipeline stores the operations. Traversal triggers the
work. A single pass can use the view directly without allocating
an intermediate container for each stage.

- A transform iterator applies the function when dereferenced. Reading
  the same element twice can repeat the computation.
- A filter over a forward range can cache its first matching position.
  This is why a filter view can need a non-`const` variable even with
  read-only input.
- An iterator may inspect extra input as it advances. Keep callbacks
  free of side effects so the result is independent of call counts.

Collect the results once to reuse an expensive computation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Ownership and lifetime

| Expression | Storage |
|---|---|
| `std::views::all(nums)` for a named vector | Borrows the vector. |
| `std::views::all(std::vector{1, 2})` | Owns the moved vector. |
| `std::views::iota(1, 4)` | Generates `1`, `2` and `3` without an array. |

Returning a view that borrows a local vector leaves a dangling view.
The same risk applies to a captured reference in a stored predicate.
Capture small thresholds by value. Even after `ranges::to`, a vector
of [string views](./16-strings-and-string-views.md) borrows its text.

Some views expose writable references. Start with a `const` source
or use `std::views::as_const` <sup>C++23</sup> for read-only access.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### More ways to combine ranges

These adaptors are in `std::views`. Use a positive size with `chunk`
and `slide`.

| Adaptor | Effect |
|---|---|
| `drop(n)` <sup>C++20</sup> | Skip up to `n` elements. |
| `reverse` <sup>C++20</sup> | Traverse a bidirectional range backward. |
| `enumerate` <sup>C++23</sup> | Pair each element with its index. |
| `zip(a, b)` <sup>C++23</sup> | Pair elements up to the shorter length. |
| `chunk(n)` <sup>C++23</sup> | Form batches of up to `n` elements. |
| `slide(n)` <sup>C++23</sup> | Form overlapping windows of size `n`. |

An unbounded `iota(1)` needs a stopping condition. Put a limit on
the input before the filter if the work must be bounded even when
nothing matches.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [38. Algorithms](./38-algorithms.md) ·
[Contents](./README.md#contents) ·
[40. Pairs, tuples and structured bindings][next] →

[next]: ./40-pairs-tuples-and-structured-bindings.md
