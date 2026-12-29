<a id="readme-top"></a>

## Enumerations and type aliases

An **enumeration** gives related choices their own type. An **alias**
gives an existing type another name. The difference matters when we
want the compiler to catch a mix-up.

### Naming the choices

Use `enum class` for a small set of named alternatives. Suppose a
customer can cancel an order until it ships.

`order_stage.cpp`

```cpp
#include <print>
#include <utility>

enum class Stage : unsigned {
    queued = 10,
    packed = 20,
    shipped = 30
};

constexpr bool can_cancel(Stage stage)
{
    switch (stage) {
    case Stage::queued:
    case Stage::packed:
        return true;
    case Stage::shipped:
        return false;
    }
    return false;
}

int main()
{
    constexpr auto stage = Stage::packed;

    std::println("{}", can_cancel(stage));        // => true
    std::println("{}", std::to_underlying(stage)); // => 20
}
```

`Stage::packed` names a value of type `Stage`. A different enum
could also have a `packed` member. Passing that member or the
integer `20` directly to `can_cancel` would be a type error.

Omitting `default` lets a compiler warn us when a new enumerator
has no case. The last return handles values with no matching name.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading and writing numeric codes

| Declaration or expression | Meaning |
|---|---|
| `enum class Size { small, large };` | The underlying type defaults to `int`. Values start at zero and increase by one. |
| `enum class Stage : unsigned` | Choose `unsigned int` as the underlying type. |
| `std::to_underlying(stage)` | Get the underlying value with its original integer type. Include `<utility>`. |
| `using enum Stage;` | Bring the enumerator names into the current scope. Keep that scope small. |

Choose explicit codes when an external format depends on them.
At an input boundary, match each accepted integer to a named value.
Use [`std::optional<Stage>`](./36-optional-variant-and-any.md)
when an unknown code simply means there is no match.

<details>
<summary><strong>Under the hood</strong> · Does a cast check the list of names?</summary>

No. With our fixed underlying type, `static_cast<Stage>(15u)`
produces a `Stage` with value 15. It has no matching enumerator.
Converting an integer to the enum performs no search through
`queued`, `packed` and `shipped`. We need a separate check to
accept only codes supported by our application.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Giving a type another name

An alias can make a declaration easier to read. For example,
`using Menu = std::vector<std::string>;` lets us write
`const Menu drinks{"tea", "coffee"};`. Include `<vector>` and
`<string>` as usual.

| Need | Declaration | What the compiler sees |
|---|---|---|
| A name for a count | `using Count = unsigned;` | Exactly `unsigned` |
| A distinct identifier | `struct OrderId { unsigned value; };` | A new class type |
| A list of named states | `enum class Stage { queued, packed };` | A new enumeration type |

If `OrderId` and `CustomerId` are both aliases of `unsigned`,
we can pass one in place of the other. Two small structures give
us a check at compile time. Neither an alias nor a wrapper around
one number requires a separate heap allocation.

The declaration `typedef unsigned Count;` also defines an alias.
The `using` form also works with [templates](./25-templates-and-generic-programming.md).
For example, `template<std::integral T> using Counts = std::vector<T>;`
defines `Counts<int>` and other lists of integral values. Include
`<concepts>` for `std::integral`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [15. Strings and string views](./15-strings-and-string-views.md) · [Contents](./README.md#contents) · [17. Structures and classes](./17-structures-and-classes.md) →
