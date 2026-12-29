<a id="readme-top"></a>

## Namespaces

A **namespace** groups related names. Two libraries can both
offer a function called `total`. A qualified name tells the compiler
which one we want.

### Qualified names

A warehouse counts the cups in a shipment. The checkout counts the
price in cents. Both calculations make sense under the name `total`
when we also say where to look.

`shipment.cpp`

```cpp
#include <print>

namespace shop::warehouse {
constexpr int total(int boxes)
{
    return boxes * 6;
}
}

namespace shop::checkout {
constexpr int total(int cups)
{
    return cups * 250;
}
}

int main()
{
    namespace warehouse = shop::warehouse;
    const int cups = warehouse::total(2);

    std::println("{} cups", cups);                         // => 12 cups
    std::println("{} cents", shop::checkout::total(cups)); // => 3000 cents
}
```

`::` is the scope resolution operator. `shop::checkout::total`
follows two namespace names to a function. In `std::println`,
`std` is the namespace of the standard library.

A namespace can be reopened to add related declarations, even in
another file. A **namespace alias** such as `warehouse` is a shorter
name for the same namespace. It adds no wrapper call or runtime
lookup.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Bringing names into scope

| Form | What does it make available? |
|---|---|
| `std::string name;` | Just this use of the fully qualified type. |
| `using std::string;` | The name `string` in this scope. |
| `namespace fs = std::filesystem;` | A short name, as in `fs::path`. |
| `using namespace shop;` | Names in `shop` participate in unqualified lookup. |

A **using-declaration** such as `using std::string;` imports a
specific name. A **using-directive** such as `using namespace shop;`
affects lookup across the namespace.

Keep broad directives out of the global scope of a header. Everyone
including that header would inherit the directive, and adding a
function to a library could make an unrelated call ambiguous.
Prefer qualified names in interfaces and local aliases where a
name is long.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Argument-dependent lookup

Sometimes the arguments themselves help C++ find a function.
Given `shop::Cup cup;`, a call to `price(cup)` can find a matching
`shop::price` even if we never wrote `using shop::price;`.
This is **argument-dependent lookup** (ADL).

<details>
<summary><strong>Under the hood</strong> · Why do some functions call <code>swap</code> without <code>std::</code>?</summary>

Generic code can use `using std::swap;` and then `swap(a, b);`.
Ordinary lookup supplies the standard overloads. ADL can add a
custom overload from the namespace of the arguments. Overload
resolution picks the best candidate.

In C++23, `std::ranges::swap(a, b)` from `<concepts>` already
handles that search. A custom swap for a resource owner can exchange
handles while leaving the underlying data in place.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping helpers local to a file

An unnamed namespace, written `namespace { ... }`, gives our
helper names internal linkage. This is useful for a parser or
calculation used only in one `.cpp` file.

Avoid unnamed namespaces in shared headers. Each translation unit
would get its own entities. For a function meant to be defined in
a header and shared across files, see
[`inline` and linkage](./11-scope-linkage-and-storage-duration.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Scope, linkage and storage duration](./11-scope-linkage-and-storage-duration.md) · [Contents](./README.md#contents) · [13. References and pointers](./13-references-and-pointers.md) →
