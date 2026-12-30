<a id='top'></a>

## Value categories

Every expression has a type and a **value category**. The category helps
determine which references can bind to the expression and which overload
a call selects.

### Classifying an expression

For an object `std::string text{"abc"};`, compare these three expressions.
Each belongs to exactly one primary category <sup>C++11</sup>.

| Category | Expression | Meaning |
|---|---|---|
| lvalue | `text` | Identifies the string for ordinary use. |
| xvalue | `std::move(text)` | Identifies the string for possible reuse. |
| prvalue | `std::string{"abc"}` | Supplies a value to initialize a result. |

Two broader categories overlap at the xvalue.

- A **glvalue** (generalized lvalue) is an lvalue or xvalue. It identifies
  an object or function.
- An **rvalue** is an xvalue or prvalue. It can bind to a compatible
  rvalue reference.

A prvalue can also compute an operand's value, as `2 + 3` does in
`(2 + 3) * 4`. A string literal such as `"abc"` is an lvalue denoting an
array. An lvalue can denote a `const` object even when assignment is invalid.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Binding and overload resolution

For arguments of type `T` without `const` or `volatile`, reference
parameters express which categories a function accepts.

| Parameter | Accepts |
|---|---|
| `T&` | A writable lvalue |
| `const T&` | An lvalue or rvalue, for reading |
| `T&&` | An rvalue |

```cpp
#include <print>
#include <string>
#include <utility>

void select_ref(const std::string&)
{
    std::println("const&");
}

void select_ref(std::string&&)
{
    std::println("&&");
}

int main()
{
    std::string text{"abc"};
    std::string&& alias = std::move(text);

    select_ref(alias);              // => const&
    select_ref(std::move(alias));   // => &&
    select_ref(std::string{"xyz"}); // => &&
    std::println("{}", text);       // => abc
}
```

Although `alias` has declared type `std::string&&`, the expression `alias`
in the first call is an lvalue. `std::move` <sup>C++11</sup> casts it to
an xvalue. Both expressions still refer to `text`. Neither overload
takes its contents, so the string remains unchanged.

A parameter of type `T` by value creates a separate object. It can be
initialized by [copying, moving or direct construction][moves].

[moves]: ./25-copy-and-move-semantics.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [23. Operator overloading](./23-operator-overloading.md) ·
[Contents](./README.md#contents) ·
[25. Copy and move semantics](./25-copy-and-move-semantics.md) →
