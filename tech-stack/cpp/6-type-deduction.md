<a id="readme-top"></a>

## Type deduction

`auto` asks the compiler to work out a type from the initializer.
The result is still a specific type, fixed before the program runs.
We choose whether to keep a value or refer to an existing object.

### Values and references

Suppose `stock` is a `std::vector<int>`. These declarations make
different promises about copies and changes.

| Declaration | What do we get? |
|---|---|
| `auto a = stock;` | An independent vector. Copying its elements takes linear time. |
| `const auto b = stock;` | An independent vector that we can't modify. |
| `auto& c = stock;` | Another name for the same vector. |
| `const auto& d = stock;` | A read-only way to access the same vector. |
| `auto&& e = stock;` | An lvalue reference here. This spelling can also bind to temporaries. |

`inventory_copy.cpp`

```cpp
#include <print>
#include <vector>

int main()
{
    std::vector stock{4, 7};
    const auto saved = stock;
    const auto& current = stock;

    stock.front() = 9;
    std::println("{} {}", saved.front(), current.front()); // => 4 9
}
```

A reference avoids copying, but it needs the original object to
stay alive. Copy when we want an independent snapshot. For cheap
values such as an `int`, keeping a value is usually the simplest
choice.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What the initializer tells us

| Declaration | Deduced type |
|---|---|
| `auto price = 250;` | `int` |
| `auto price = 250U;` | `unsigned int` |
| `auto price{250};` | `int` |
| `auto prices = {250, 300};` | `std::initializer_list<int>` |
| `auto label = "tea";` | `const char*` |
| `std::array prices{250, 300};` | `std::array<int, 2>` |

The last row uses **class template argument deduction**. We name
the class template and let the compiler deduce its arguments.
For `std::array`, all the arguments must deduce the **same** element
type. Mixing `250` and `300U` fails because the first is an `int`
and the second is an `unsigned int`.

Use an explicit type when the choice matters. For example,
`std::string label = "tea";` gives us an owning string. The literal
alone would give `auto` a pointer.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### `decltype` and return types

`decltype` asks for a type without running the expression. For
a plain name, it gives the declared type. For most other expressions,
it also reflects the [value category](./22-value-categories-and-move-semantics.md).

Suppose we declare `int cups = 3;` and `int& alias = cups;`.

| Expression | Type |
|---|---|
| `decltype(cups)` | `int` |
| `decltype(alias)` | `int&` |
| `decltype((cups))` | `int&` |
| `decltype(cups + 1)` | `int` |
| `decltype(std::move(cups))` | `int&&` |

<details>
<summary><strong>Under the hood</strong> · How can parentheses change a return type?</summary>

Suppose a function takes `int& cups`. With `auto` as the return
type, `return cups;` returns a value. With `decltype(auto)`, the
same statement returns `int&` because that is the declared type.

For a local `int` variable, `decltype(auto)` and `return local;`
can return a value, while `return (local);` can deduce a reference
to an object that dies at the end of the call. When a function
is meant to return a reference, an explicit reference type makes
the lifetime question easier to spot.

</details>

**Can the caller use just a declaration?** With `auto label();`
the compiler must see the definition to deduce the result before
a call. For a library function defined in a separate source file,
publish `auto label() -> std::string;` or `std::string label();`
in a header that includes `<string>`. Both make it clear that
the returned string owns its text. The caller can still write
`auto text = label();`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Constants and compile-time evaluation](./5-constants-and-compile-time-evaluation.md) · [Contents](./README.md#contents) · [7. Operators and expressions](./7-operators-and-expressions.md) →
