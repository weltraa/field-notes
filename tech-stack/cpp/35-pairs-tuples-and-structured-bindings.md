<a id="readme-top"></a>

## Pairs, tuples and structured bindings

A function can return several related values as one object.
**Structured bindings** let the caller give each part a local
name as soon as the result arrives.

### Choosing a result type

| Form | When does it read well? | Header |
|---|---|---|
| `std::pair<int, bool>` | Two positions whose roles are clear at the call site | `<utility>` |
| `std::tuple<int, int, bool>` | A small group of positional values in generic code | `<tuple>` |
| `struct Bill { int subtotal; int total; };` | A domain result whose fields need names everywhere | No library header required |

A pair exposes `first` and `second`. With tuples, use
`std::get<0>(result)` for the first field. `std::get<bool>(result)`
works when `bool` occurs exactly once. The index or type must be
known at compile time.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Returning a named result

A shop adds a fixed fee to the subtotal. Both numbers are prices,
so names help prevent mixing them up.

`receipt_totals.cpp`

```cpp
#include <print>

struct Bill {
    int subtotal;
    int total;
};

constexpr Bill checkout(int subtotal, int fee)
{
    return {.subtotal = subtotal, .total = subtotal + fee};
}

int main()
{
    const auto [before_fee, after_fee] = checkout(750, 25);
    std::println("{} {}", before_fee, after_fee); // => 750 775
}
```

The caller can also keep the result together with
`const auto bill = checkout(750, 25);` and read `bill.total`.
There are no output variables to initialize before calling the
function. The returned `Bill` is constructed directly as the result.

**Does the compiler match the names?** A structured binding uses
the order of the fields. The first name above binds to `subtotal`
regardless of its spelling. This is a reason to prefer member access
when the meaning depends on several similar fields.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Binding by value or reference

Assume `entry` is a named `std::pair<std::string, int>`.

| Binding | What happens? |
|---|---|
| `auto [name, count] = entry;` | Copy the pair. Changes affect only the copy. |
| `auto& [name, count] = entry;` | Bind to the original fields. Incrementing `count` updates `entry.second`. |
| `const auto& [name, count] = entry;` | Read the original fields without copying the string. |
| `auto&& [name, count] = expression;` | Bind according to the expression's value category. Useful in generic loops. |

<details>
<summary><strong>Under the hood</strong> · What does <code>auto</code> describe here?</summary>

A structured binding first introduces a hidden object or reference.
The individual names give access to its components. In the first
row above, C++ copies the pair once. Binding the two names adds
no second copy of the fields.

In `for (const auto& [key, value] : counts)`, we borrow each map
entry. With `auto` alone we would copy each entry, potentially
including a string allocation.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Unpacking arguments

`std::apply` from `<tuple>` calls a function with the elements of a
tuple-like object as separate arguments. For example, we can pass
a saved pair of charges to a function that adds them.

`saved_charges.cpp`

```cpp
#include <print>
#include <tuple>
#include <utility>

int main()
{
    constexpr std::pair charges{750, 25};
    constexpr auto add = [](int subtotal, int fee) { return subtotal + fee; };

    std::println("{}", std::apply(add, charges)); // => 775
}
```

Use `std::tie(first, second) = charges;` to assign into two
existing variables. For new names, a structured binding keeps
declaration and initialization together.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [34. Ranges and views](./34-ranges-and-views.md) · [Contents](./README.md#contents) · [36. Optional, variant and any](./36-optional-variant-and-any.md) →
