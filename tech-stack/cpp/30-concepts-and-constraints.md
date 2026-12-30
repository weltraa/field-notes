<a id='top'></a>

## Concepts and constraints

A **constraint** limits which arguments a template accepts. A
**concept** <sup>C++20</sup> gives a set of requirements a name so
callers can see what their types must provide.

### Standard concepts

Start with a standard concept from `<concepts>` or `<ranges>`.
Choose the weakest requirement that supports the algorithm. A single
pass over the elements rarely needs random access.

| Concept | Requirement |
|---|---|
| `std::integral<T>` | An integral type, including `bool`. |
| `std::floating_point<T>` | A floating-point type. |
| `std::totally_ordered<T>` | Comparisons that define a total order. |
| `std::predicate<F, const T&>` | A callable test on a read-only value. |
| `std::ranges::input_range<R>` | Readable in one pass. |
| `std::ranges::forward_range<R>` | Supports repeated traversal. |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Describing an operation

Unrelated types can satisfy a concept by providing the required
operations. An **adapter** can wrap an existing type and translate
its interface into the operation we need.

```cpp
#include <concepts>
#include <cstddef>
#include <print>

template<class T>
concept Sized = requires(const T& obj) {
    { obj.size() } -> std::same_as<std::size_t>;
};

constexpr bool fits(const Sized auto& obj, std::size_t limit)
{
    return obj.size() <= limit;
}

struct Block {
    std::size_t bytes;
};

struct ByteCount {
    Block block;

    constexpr std::size_t size() const { return block.bytes; }
};

int main()
{
    constexpr ByteCount data{Block{16}};
    static_assert(!Sized<Block>);
    static_assert(Sized<ByteCount>);
    static_assert(fits(data, 16));
    std::println("{}", fits(data, 15)); // => false
}
```

`ByteCount` uses composition to adapt `Block`. The **abbreviated
function template** `fits` <sup>C++20</sup> deduces its first argument's
type and checks `Sized`. The concept verifies the interface. The caller
must still ensure that the size and limit use the same units.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Two meanings of `requires`

A **requires-expression** <sup>C++20</sup> checks whether expressions
and types are valid. It never executes the operations it tests.
In `requires(const T& obj)`, `obj` is a hypothetical parameter.

| Requirement | What it checks |
|---|---|
| `obj.size();` | The expression is valid. |
| `typename T::value_type;` | A nested type exists. |
| `{ obj.size() } noexcept;` | The operation is nonthrowing. |
| `requires (T::limit > 0);` | A nested constraint holds. |

The arrow in the example checks the expression's type and value
category. `std::same_as<std::size_t>` requires an exact match.
Use `std::convertible_to<std::size_t>` when conversion is acceptable.

A **requires-clause** restricts a declaration. For example,
`template<class T> requires Sized<T>` constrains a template by type.
A clause such as [`requires (N > 0)`][bounds] constrains a value.
An unsatisfied constraint removes a function from consideration during
overload resolution. If no viable overload remains, the call is ill-formed.

[bounds]: ./29-templates-and-generic-programming.md#finding-a-range-of-values

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Refining a concept

Combine requirements with `&&` and alternatives with `||`. A concept
defined as `Sized<T> && std::copyable<T>` refines `Sized<T>`.

Reusing the named concept lets the compiler recognize the common
constraint and prefer the more constrained of two otherwise matching
overloads. Repeating the same expression at two source locations can
produce distinct atomic constraints and make the call ambiguous.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [29. Templates and generic programming][previous] ·
[Contents](./README.md#contents) ·
[31. Type traits and metaprogramming](./31-type-traits-and-metaprogramming.md) →

[previous]: ./29-templates-and-generic-programming.md
