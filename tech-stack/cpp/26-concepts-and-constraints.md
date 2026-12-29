<a id="readme-top"></a>

## Concepts and constraints

A **constraint** limits which template arguments are accepted.
A **concept** gives a set of requirements a name. This helps a
caller answer a practical question before reading the function
body. What must my type provide?

### Starting with a standard concept

When a standard concept describes the operation, use it directly.

| Need | Concept | Header |
|---|---|---|
| An integral type, including `bool` | `std::integral<T>` | `<concepts>` |
| A floating-point type | `std::floating_point<T>` | `<concepts>` |
| A type with a total order | `std::totally_ordered<T>` | `<concepts>` |
| A callable test on `T` | `std::predicate<F, const T&>` | `<concepts>` |
| A range readable in one pass | `std::ranges::input_range<R>` | `<ranges>` |
| A range we can revisit | `std::ranges::forward_range<R>` | `<ranges>` |

Choose the weakest requirement that supports the algorithm.
Requiring random access for a single forward pass would rule out
a linked list for no benefit.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Describing an operation

Suppose we can pay for a bike ride or for parking at the same
kiosk. We want to compare either charge with a budget. Both
charges must use cents.

`rental_quote.cpp`

```cpp
#include <concepts>
#include <print>

template<class T>
concept Billable = requires(const T& item) {
    { item.charge_cents() } -> std::same_as<unsigned>;
};

constexpr bool fits_budget(const Billable auto& item, unsigned budget)
{
    return item.charge_cents() <= budget;
}

struct BikeRental {
    unsigned hours{};

    constexpr unsigned charge_cents() const
    {
        return hours == 0 ? 0u : 500u;
    }
};

struct ParkingTicket {
    unsigned cents_due{};
};

struct ParkingCharge {
    ParkingTicket ticket;

    constexpr unsigned charge_cents() const
    {
        return ticket.cents_due;
    }
};

int main()
{
    constexpr BikeRental ride{.hours = 2};
    constexpr ParkingCharge parking{ParkingTicket{350}};

    static_assert(Billable<BikeRental>);
    static_assert(!Billable<ParkingTicket>);
    static_assert(fits_budget(parking, 350));
    static_assert(!fits_budget(parking, 349));
    std::println("{}", fits_budget(ride, 600)); // => true
    std::println("{}", fits_budget(ride, 400)); // => false
}
```

1. `requires(const T& item)` introduces a hypothetical read-only item.
2. The expression in braces must be valid for that item.
3. The arrow requires the expression's type to be exactly `unsigned`.
   If a conversion is acceptable, consider `std::convertible_to<unsigned>`.
4. `const Billable auto&` makes `fits_budget` an abbreviated function
   template. The type is deduced and checked at the call site.

The rental can satisfy `Billable` without inheriting a base class.

**What if we can't change the ticket?** Suppose another library
supplies `ParkingTicket`. The **adapter** `ParkingCharge` holds a
ticket and translates the call to a field read. This is composition.
We can now use `fits_budget` unchanged for both purchases.

The concept checks the interface. The last two assertions check
the rule that an exact fit is allowed and one cent short is enough
to fail. We still need to confirm that the source reports cents.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Two meanings of `requires`

| Form | What it does |
|---|---|
| `requires(const T& x) { x.size(); }` | A **requires-expression**. Test whether the operation is valid. |
| `requires Billable<T>` | A **requires-clause**. Limit a template to billable types. |
| `requires (N > 0)` | A clause can also check a compile-time value, as in [`bounds`](./25-templates-and-generic-programming.md). |

Inside a requires-expression, use `typename T::value_type;` to
require a nested type. A compound requirement such as
`{ x.size() } noexcept;` also checks that the expression cannot
throw according to its declaration.

<details>
<summary><strong>Under the hood</strong> · Does checking the concept calculate the charge twice?</summary>

No. The compiler checks the expression without executing it.
There is no runtime concept object or extra call to `charge_cents`.
If the constraint fails, this function drops out of overload
resolution. A call with no suitable candidate fails to compile.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Refining a concept

Suppose a discount needs a price **and** a membership test.
Define the stricter concept by combining `Billable<T>` with the
extra requirement using `&&`. Use `||` to accept alternatives.

Reusing the named concept helps the compiler recognize the stricter
constraint when choosing between otherwise matching overloads.
Two separately written tests that look identical may count as
different constraints and make a call ambiguous.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [25. Templates and generic programming](./25-templates-and-generic-programming.md) · [Contents](./README.md#contents) · [27. Type traits and metaprogramming](./27-type-traits-and-metaprogramming.md) →
