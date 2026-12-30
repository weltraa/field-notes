<a id='top'></a>

## Type deduction

With `auto` <sup>C++11</sup>, the compiler deduces a type from an
initializer. That type is fixed before the program runs. The
declaration controls whether we keep a value or bind a reference.

### Values and references

Suppose `nums` is a mutable `std::vector<int>`.

| Declaration | Result |
|---|---|
| `auto a = nums;` | An independent vector |
| `const auto b = nums;` | A read-only copy |
| `auto& c = nums;` | A reference to the original vector |
| `const auto& d = nums;` | Read-only access to the original vector |
| `auto&& e = nums;` | An lvalue reference here |

```cpp
#include <print>
#include <vector>

int main()
{
    std::vector<int> nums{4, 7};
    const auto saved = nums;
    const auto& current = nums;

    nums.front() = 9;
    std::println("{} {}", saved.front(), current.front()); // => 4 9
}
```

Copying a vector takes time proportional to its size. A
[reference](./13-references.md) avoids the copy and requires the
original object to stay alive. Copy for an independent snapshot or
a cheap value such as an `int`.

Plain `auto` drops top-level `const` and references. It preserves
qualifiers on a pointed-to object. For example, copying a `const int*`
still yields a pointer to a const integer.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### What the initializer tells us

| Declaration | Deduced type |
|---|---|
| `auto n = 42;` | `int` |
| `auto n = 42U;` | `unsigned int` |
| `auto n{42};` | `int` |
| `auto values = {2, 3};` | `std::initializer_list<int>` |
| `auto text = "abc";` | `const char*` |
| `const auto& text = "abc";` | `const char (&)[4]` |
| `std::array values{2, 3};` | `std::array<int, 2>` |

Direct-list deduction with `auto` requires one element. The `= {...}`
form deduces an initializer list whose elements must agree on a type.
Include `<initializer_list>` when using that facility.

Plain `auto` converts an array to a pointer to its first element.
Binding a reference preserves the array bound. To own a copy of
the text, spell out `std::string text = "abc";` with `<string>`.

The last row uses **class template argument deduction** <sup>C++17</sup>.
The deduction guide for `std::array` from `<array>` requires identical
element types. Mixing `2` and `3U` fails that check.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Function template deduction

A [function template](./29-templates-and-generic-programming.md)
<sup>C++98</sup> deduces type arguments by matching parameter patterns
against call arguments. The same patterns explain most uses of `auto`.

```cpp
#include <cstddef>
#include <print>

template<class T, std::size_t N>
constexpr std::size_t length(const T (&)[N]) noexcept
{
    return N;
}

int main()
{
    constexpr int values[]{3, 5, 8};
    static_assert(length(values) == 3);
    std::println("{}", length("abc")); // => 4
}
```

The reference parameter preserves the array type. For `"abc"`, the
compiler deduces `T` as `char` and `N` as `4`, including the terminator.

A **forwarding reference** `T&&` <sup>C++11</sup> with a deduced,
unqualified `T` binds to both lvalues and rvalues. For a mutable
`int` lvalue, `T` becomes `int&` and the parameter collapses to `int&`.
For the argument `3`, `T` is `int` and the parameter is `int&&`.
`auto&&` follows that rule for ordinary expressions.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### `decltype` and return types

`decltype` <sup>C++11</sup> inspects a type without evaluating the
operand. For an ordinary unparenthesized variable name, it gives
the declared type. Other expressions generally reflect their
[value category](./24-value-categories.md).

Given `int n = 3;` and `int& ref = n;`, the following results apply.

| Expression | Type | Reason |
|---|---|---|
| `decltype(n)` | `int` | Declared type |
| `decltype(ref)` | `int&` | Declared reference type |
| `decltype((n))` | `int&` | Lvalue |
| `decltype(n + 1)` | `int` | Prvalue |
| `decltype(std::move(n))` | `int&&` | Xvalue |

For a function taking `int& n`, `return n;` with a deduced `auto`
return type <sup>C++14</sup> returns a value. With `decltype(auto)`
<sup>C++14</sup> it returns `int&`. Parentheses can change the result.
For an ordinary automatic local `int x`, `return x;` with
`decltype(auto)` gives `int`. With `return (x);` the move-eligible
expression is an xvalue <sup>C++23</sup>, so the result is a dangling
`int&&`. Spell out an intended reference return type and check the
lifetime of the referenced object.

A caller of `auto label();` needs the definition before the call to
deduce the return type. For a separately compiled library, declare
`std::string label();` or `auto label() -> std::string;` <sup>C++11</sup>
in a header that includes `<string>`. Both declare an owning result
up front.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [05. Constants and compile-time evaluation][previous] ·
[Contents](./README.md#contents) ·
[07. Expressions and operators](./07-expressions-and-operators.md) →

[previous]: ./05-constants-and-compile-time-evaluation.md
