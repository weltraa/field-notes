<a id="readme-top"></a>

## Undefined behavior and portability

A program can compile, print the answer we expected and still
depend on a rule the language never promised. Before timing a
change, check that both versions solve the same problem for every
input we plan to measure.

### What does the language promise?

| Category | What it means | Example |
|---|---|---|
| Defined | The standard specifies the result for these inputs. | Integer division `-7 / 2` gives `-3`. |
| Implementation-defined | The implementation chooses and documents the choice. | Whether plain `char` is signed. |
| Unspecified | Several outcomes are permitted. The choice can vary. | Which argument to `report(left(), right())` is evaluated first. |
| Undefined behavior | The standard imposes no requirements on the behavior. | Signed integer overflow, an invalid dereference or a data race. |

Use separate statements if two calls must run in a particular
order. For portability, check [numeric limits](./3-fundamental-types-and-limits.md)
and specify a file's byte order and field widths. Copying a class's
memory straight to disk can include padding, addresses and details
of one implementation's layout.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a boundary without overflowing

A customer wants `count` items starting at `offset`. Testing
`offset + count <= items.size()` looks natural, but an unsigned
addition can wrap around and pass the check.

`window.cpp`

```cpp
#include <array>
#include <cstddef>
#include <limits>
#include <optional>
#include <print>
#include <span>

[[nodiscard]] auto window(std::span<const int> items,
                          std::size_t offset, std::size_t count)
    -> std::optional<std::span<const int>>
{
    if (offset > items.size() || count > items.size() - offset) {
        return std::nullopt;
    }
    return items.subspan(offset, count);
}

int main()
{
    constexpr std::array items{10, 20, 30, 40};
    constexpr auto huge = std::numeric_limits<std::size_t>::max();

    const auto middle = window(items, 1, 2);
    if (middle) {
        std::println("{}", middle->size()); // => 2
    }
    std::println("{}", window(items, 4, 0).has_value()); // => true
    std::println("{}", window(items, 1, huge).has_value()); // => false
}
```

Short-circuiting ensures the subtraction runs only when `offset`
fits. An empty window at the end is valid. A missing result means
the request was invalid. Returning a [span](./14-arrays-and-spans.md)
copies no elements. The caller must keep the original storage alive.

<details>
<summary><strong>Under the hood</strong> · Why can a check disappear with optimization?</summary>

For a signed `int x`, every defined evaluation of `x + 1 > x` is
true. A compiler can therefore replace the comparison with `true`.
At the largest possible `x`, the addition already has undefined
behavior. Check `x` against the limit before adding.

Unsigned arithmetic has well-defined wraparound. In `window` that
wraparound would still be a logic error and could lead to an invalid
call to `subspan`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A checklist before optimizing

| Check | Where bugs hide |
|---|---|
| Lifetime | A view into a temporary string, a reference captured by a delayed task or a pointer into a reallocated vector. |
| Bounds | `operator[]`, `front()` on an empty container and dereferencing the end iterator. |
| Types | A narrowing conversion or a cast followed by access through an incompatible type. |
| Preconditions | A comparator that uses `<=` for sorting or a binary search on a range with the wrong ordering. |
| Synchronization | Two threads modifying shared data without an ordering guarantee. |

With GCC, try this diagnostic build. AddressSanitizer can catch
many invalid accesses. UndefinedBehaviorSanitizer can detect
problems such as signed overflow on the paths we exercise.

```sh
g++ -std=c++23 -g -O1 -Wall -Wextra -pedantic-errors \
    -fsanitize=address,undefined -fno-omit-frame-pointer window.cpp -o window
./window
```

Try empty, single-element, largest valid and first invalid inputs.
A clean run covers only the paths taken. Use a separate build for
a race detector when testing concurrent code.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Measuring a useful change

Suppose we need to know whether **any** order is late. Collecting
all late orders in a new vector examines the whole input and stores
every match. `std::ranges::any_of(orders, is_late)` can stop at
the first match and doesn't need a result container.

| Input | Work a short-circuiting scan needs |
|---|---|
| First order is late | Check one order. |
| Last order is the only late one | Check every order. |
| No late orders | Check every order. |

1. Choose the question first. If we need all the late orders for a
   report, a Boolean result solves a different problem.
2. Prepare representative input outside the timed region. Compare
   outputs, then time an optimized build without diagnostic instrumentation.
3. Use [`std::chrono::steady_clock`](./42-time-and-chrono.md) for
   intervals. Repeat the work, use its result and keep printing
   outside the interval. Check that the compiler hasn't eliminated
   or moved the work.
4. Compare the distribution across runs along with input size,
   allocations and time. A small improvement on one input may cost
   more than it saves on another.

**Keep a test at the public interface.** For the
[ticket gate](./40-preprocessor-headers-and-modules.md#hiding-an-implementation),
replay the same sequence of new and repeated tickets against both
collections. Check that each admits exactly the same visits.
Measure construction separately from admissions and record peak
memory too. A faster lookup can cost more space per gate.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [45. Coroutines and generators](./45-coroutines-and-generators.md) · [Contents](./README.md#contents)
