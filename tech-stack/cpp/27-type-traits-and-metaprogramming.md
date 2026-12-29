<a id="readme-top"></a>

## Type traits and metaprogramming

A **type trait** lets us ask a question about a type or form a
related type at compile time. Most of the traits we need are
already in `<type_traits>`.

### Asking about a type

Suppose a function receives `const int&`. We might want to know
how the argument arrived, or what kind of value it refers to.
Those are different questions.

| For `using T = const int&;` | Result | Why? |
|---|---|---|
| `std::is_reference_v<T>` | `true` | `T` is a reference. |
| `std::is_const_v<T>` | `false` | The referred-to integer is constant. A reference itself has no top-level `const`. |
| `std::remove_reference_t<T>` | `const int` | Remove the reference and keep the qualification. |
| `std::remove_cvref_t<T>` | `int` | Remove the reference and top-level `const` or `volatile`. |
| `std::is_same_v<std::remove_cvref_t<T>, int>` | `true` | The resulting type is exactly `int`. |

Read the suffix first. `_v` gives us a value and `_t` gives us
a type. For instance, `std::is_enum_v<T>` recognizes any enumeration,
while `std::is_scoped_enum_v<T>` recognizes scoped enumerations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Selecting an implementation

Our shop receives signed changes in stock and unsigned counts.
A signed change can represent a loss. An unsigned count can't be
negative.

`stock_change.cpp`

```cpp
#include <concepts>
#include <print>
#include <type_traits>

constexpr bool is_loss(std::integral auto change)
{
    using Amount = decltype(change);

    if constexpr (std::is_signed_v<Amount>) {
        return change < 0;
    } else {
        return false;
    }
}

int main()
{
    static_assert(is_loss(-3));
    static_assert(!is_loss(3u));

    std::println("{}", is_loss(-2)); // => true
    std::println("{}", is_loss(2u)); // => false
}
```

- `std::integral` constrains which arguments we accept.
- `decltype(change)` gives the deduced parameter type.
- `if constexpr` chooses the code for that type. The check
  `change < 0` can still use a value read at runtime.

<details>
<summary><strong>Under the hood</strong> · Does every call test the type?</summary>

For `is_loss(2u)`, the compiler instantiates the function with
`unsigned int`. It discards the signed branch for that specialization.
There's no runtime type test. Both branches must still parse, and
errors independent of the template arguments can still be diagnosed.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing the simplest tool

In **metaprogramming**, code helps decide which types or operations
become part of the program. Start with the question we need to answer.

| Goal | Start with |
|---|---|
| Compute a value, such as the area of a rectangle | An ordinary `constexpr` function |
| Check a rule at compile time | `static_assert(condition)` |
| Describe which calls are valid | A [concept or constraint](./26-concepts-and-constraints.md) |
| Select between two types | `std::conditional_t<condition, A, B>` |
| Choose code inside a template | `if constexpr` |

If the same expression already works for every accepted type,
write it once. Extra template specializations can increase build
time and code size. A trait is worth adding when the answer changes
what the program needs to do.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [26. Concepts and constraints](./26-concepts-and-constraints.md) · [Contents](./README.md#contents) · [28. Lambdas and function objects](./28-lambdas-and-function-objects.md) →
