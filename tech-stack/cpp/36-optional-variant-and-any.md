<a id="readme-top"></a>

## Optional, variant and any

Choose a type that describes the states we actually allow.

| Question | Type | Header |
|---|---|---|
| Might a price be missing? | `std::optional<int>` | `<optional>` |
| Is an order for pickup or delivery? | `std::variant<Pickup, Delivery>` | `<variant>` |
| Can an extension supply a value of an unknown copyable type? | `std::any` | `<any>` |

### A value that might be missing

A price of zero can mean a free gift. Use `std::nullopt` for a
missing price so the two cases stay distinct.

`find_price.cpp`

```cpp
#include <optional>
#include <print>
#include <string_view>

constexpr std::optional<int> price_of(std::string_view item)
{
    if (item == "tea") {
        return 180;
    }
    if (item == "gift") {
        return 0;
    }
    return std::nullopt;
}

int main()
{
    const auto price = price_of("gift");
    std::println("{}", price.has_value()); // => true
    std::println("{}", price.value_or(500)); // => 0

    const auto cents = price_of("tea")
        .transform([](int amount) { return amount * 2; });
    std::println("{}", cents.value_or(0)); // => 360
}
```

`if (price)` tests presence. After that check, `*price` reads
the value. Calling `price.value()` on an empty optional throws
`std::bad_optional_access`. Dereferencing it with `*` requires a value.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Combining optional operations

A function can transform the price only when one exists. The type
of result we want determines which operation to use.

| Call | When `price` holds a value | When it is empty |
|---|---|---|
| `price.transform(f)` | Wrap the result of `f` in an optional. | Stay empty. |
| `price.and_then(f)` | Return the optional produced by `f`. | Stay empty. |
| `price.or_else(f)` | Keep the price. | Call `f()` for a replacement optional of the same type. |
| `price.value_or(500)` | Return the price. | Return `500`. |

Use `and_then` when a second operation can also fail. It saves us
from handling a nested optional. If callers need the **reason** a
price is missing, consider [`std::expected`](./37-error-handling-exceptions-and-expected.md).

<details>
<summary><strong>Under the hood</strong> · Will an expensive fallback run every time?</summary>

In `price.value_or(fetch_default())`, the function argument is
evaluated even when a price is present. In
`price.or_else([] { return price_of("tea"); })`, the lambda body
runs only if the optional is empty. This matters when the fallback
performs a lookup or reads a file.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A choice between known types

A pickup needs a counter number. A delivery needs an address.
A variant holds one alternative at a time, so a pickup doesn't
need a placeholder address.

`fulfillment.cpp`

```cpp
#include <print>
#include <string>
#include <variant>

struct Pickup {
    int counter;
};

struct Delivery {
    std::string address;
};

using Fulfillment = std::variant<Pickup, Delivery>;

struct PrintLabel {
    void operator()(const Pickup& order) const
    {
        std::println("Counter {}", order.counter);
    }

    void operator()(const Delivery& order) const
    {
        std::println("Ship to {}", order.address);
    }
};

int main()
{
    const Fulfillment order = Pickup{3};
    std::visit(PrintLabel{}, order); // => Counter 3
}
```

`std::visit` needs a valid call for every alternative. For a
single question, `std::get_if<Pickup>(&order)` returns a pointer
or `nullptr`. The variant stores its alternative inside itself
and needs room for the largest one. A stored string can still
allocate its own characters.

If changing alternatives throws, a variant can become
`valueless_by_exception()`. Visiting it then throws
`std::bad_variant_access`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### An open set of types

Use `std::any` when the set of possible types is open and a
consumer knows which type to request. With `std::any data = 42;`,
`std::any_cast<int>(&data)` returns a pointer to the integer.
`std::any_cast<long>(&data)` returns `nullptr`. The check is for
an exact type and performs no numeric conversion.

A value cast such as `std::any_cast<long>(data)` throws
`std::bad_any_cast` on a mismatch. The stored type must be
copy-constructible, and storage can require an allocation.
When we know the alternatives, a variant lets the compiler check
the visitor for us.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [35. Pairs, tuples and structured bindings](./35-pairs-tuples-and-structured-bindings.md) · [Contents](./README.md#contents) · [37. Error handling, exceptions and expected](./37-error-handling-exceptions-and-expected.md) →
