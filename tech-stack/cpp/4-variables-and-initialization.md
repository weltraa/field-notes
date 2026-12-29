<a id="readme-top"></a>

## Variables and initialization

A **declaration** introduces a name and its type. An **initializer**
gives the object its starting value. If we have the value already,
we can do both on the same line.

### Giving an object a value

Suppose a customer asks for an extra cup. We can keep the original
quantity and calculate a new total independently.

`extra_cup.cpp`

```cpp
#include <print>

int main()
{
    constexpr int cents_per_cup{250};
    const int requested{2};
    const bool extra{true};
    const int cups = requested + (extra ? 1 : 0);
    const int total = cups * cents_per_cup;

    std::println("{} cups for {} cents", cups, total); // => 3 cups for 750 cents
}
```

Each name has one job. From `total` we can follow the calculation
back to its inputs without searching for earlier assignments.

- Give each variable its own declaration. In `int* p, q;` only `p`
  is a pointer.
- Declare the name close to its first use. If only one branch needs
  a value, calculate it inside that branch.
- Use `const` for a value that stays fixed. Keep a variable writable
  when changing it is the point, as with a loop counter.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading the syntax

| Declaration inside a function | What happens? |
|---|---|
| `int count;` | An ordinary automatic `int` has an indeterminate value. Assign before reading it. |
| `int count{};` | Start at zero. |
| `int count{3};` | Direct list initialization. Narrowing conversions are rejected. |
| `int count = 3;` | Copy initialization. The name describes the syntax, even when no copy takes place. |
| `int count(3);` | Direct initialization with parentheses. |
| `int count = 3.9;` | Allowed, but drops the fraction. `int count{3.9};` is ill-formed. |

Use `{}` when an empty or zero initial value is meaningful.
An arbitrary zero can hide a missing calculation.

**Why does `Widget item();` fail to create a widget?** C++ reads
this as a declaration of a function called `item` returning a
`Widget`. Write `Widget item{};` to create the object.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Braces and constructors

Braces and parentheses can choose different constructors. Given
`std::vector<int>` from `<vector>`, read the punctuation first.

| Declaration | Contents |
|---|---|
| `std::vector<int> counts(3);` | Three zeros |
| `std::vector<int> counts{3};` | One element, `3` |
| `std::vector<int> counts(3, 5);` | Three copies of `5` |
| `std::vector<int> counts{3, 5};` | Two elements, `3` and `5` |

For a nonempty list, C++ tries applicable `std::initializer_list`
constructors first. Use parentheses when you mean a size and an
initial value.

<details>
<summary><strong>Under the hood</strong> · Can initializing later cost extra work?</summary>

Given a function returning a vector, `auto items = load_items();`
lets the returned value initialize `items` directly. With
`std::vector<int> items;` followed by `items = load_items();`,
we first create an empty vector and then assign to it.
The optimizer might remove extra work. Initializing at the declaration
also lets us use `const` if we only need to read the result.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Fundamental types and limits](./3-fundamental-types-and-limits.md) · [Contents](./README.md#contents) · [5. Constants and compile-time evaluation](./5-constants-and-compile-time-evaluation.md) →
