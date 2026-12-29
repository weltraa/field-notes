<a id="readme-top"></a>

## Functions and overloading

A function describes an operation by its inputs and result. Before
writing its body, try reading a call. Can we tell which values go
in, what comes back and what might change?

### A function with two results

A bakery packs rolls into bags. We need the number of full bags and
the number of rolls left over. Give both results names.

`bag_count.cpp`

```cpp
#include <print>

struct Packing {
    unsigned full_bags{};
    unsigned loose_rolls{};
};

[[nodiscard]] constexpr Packing pack(unsigned rolls, unsigned bag_size = 6)
{
    if (bag_size == 0) {
        return {.full_bags = 0, .loose_rolls = rolls};
    }
    return {.full_bags = rolls / bag_size, .loose_rolls = rolls % bag_size};
}

int main()
{
    constexpr auto order = pack(17);
    static_assert(order.full_bags == 2);
    static_assert(order.loose_rolls == 5);

    const auto [bags, loose] = pack(17, 4);
    std::println("{} bags, {} loose", bags, loose); // => 4 bags, 1 loose
}
```

- The **return type** `Packing` describes one result with two fields.
  The [structured binding](./35-pairs-tuples-and-structured-bindings.md)
  gives those fields local names.
- The **parameters** are `rolls` and `bag_size`. In `pack(17, 4)`
  the **arguments** are `17` and `4`.
- `[[nodiscard]]` asks the compiler to warn about an ignored result.
- The guard defines what a bag size of zero means here. All the
  rolls stay loose. The calculation has no printing or shared state.

<details>
<summary><strong>Under the hood</strong> · When is a default argument evaluated?</summary>

The caller supplies the default each time it omits the argument.
If the default were `current_bag_size()`, `pack(17)` would run that
function on every call. `pack(17, 4)` would skip it entirely.

Names in a default argument are looked up where the default is
declared. If we change `6` to `8` in a shared header, recompile
the callers so their calls pick up the new value.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Declaring a function

A **declaration** such as `int price(int cups);` tells the compiler
how to check a call. A **definition** also supplies the body.
Make the declaration visible before calling the function.

| Intent | Signature |
|---|---|
| Take no arguments and return a count | `int count();` |
| Return no value | `void print_receipt();` |
| Read a cheap independent value | `int price(int cups);` |
| Read a larger object without copying | `int total(const Order& order);` |
| Change an existing object | `void restock(Inventory& stock);` |

If several arguments travel together and have a clear meaning, give
them a type such as `Dimensions`. Keep independent inputs separate.
A call like `resize(80, 60, true, false)` leaves the reader guessing
what each flag controls.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Default arguments and overloads

A **default argument** supplies a missing trailing value. In our
example `pack(17)` calls the same function as `pack(17, 6)`.
Write the default once, on the declaration visible to callers.

Use **overloads** when the same operation naturally accepts different
kinds of input. Suppose we declare both `void show(int);` and
`void show(double);`.

| Call | Which function wins? |
|---|---|
| `show(2)` | The `int` overload is an exact match. |
| `show(2.5)` | The `double` overload is an exact match. |
| `show(2.5f)` | Promotion to `double` wins over conversion to `int`. |
| `show(2L)` | Ambiguous. Neither conversion is better. |

A different return type alone can't distinguish two overloads.
Adding `void show(int, int = 0);` would make `show(2)` ambiguous
too. When the only difference is a missing value, one function
with a default keeps the behavior in one place.

**Who chooses the default?** Use `bag_size = 6` when six is part
of the public contract. If the warehouse chooses a different bag
size each season, offer two overloads from the start.

| Public declaration | Decision |
|---|---|
| `Packing pack(unsigned rolls);` | The library reads the current size and delegates to the other overload. |
| `Packing pack(unsigned rolls, unsigned bag_size);` | The caller chooses the size explicitly. |

Define the one-argument overload in the source file. The policy
can then change in the library. Remove the default from the
two-argument declaration so `pack(17)` remains unambiguous.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Control flow](./9-control-flow.md) · [Contents](./README.md#contents) · [11. Scope, linkage and storage duration](./11-scope-linkage-and-storage-duration.md) →
