<a id='top'></a>

## Namespaces

A **namespace** <sup>C++98</sup> groups related names. Two libraries
can expose the same name without a collision when callers qualify
it with the appropriate namespace.

### Qualified names

The scope resolution operator `::` tells the compiler where to look.
A leading `::` starts lookup in the global namespace. In `std::println`,
`std` names the standard library's namespace.

```cpp
#include <print>

namespace geometry::plane {
    struct Point {
        int x;
        int y;
    };

    constexpr int dimensions(Point)
    {
        return 2;
    }
}

namespace geometry::space {
    struct Point {
        int x;
        int y;
        int z;
    };

    constexpr int dimensions(Point)
    {
        return 3;
    }
}

int main()
{
    namespace flat = geometry::plane;
    const flat::Point p{1, 2};
    const geometry::space::Point q{1, 2, 3};

    std::println("{}", flat::dimensions(p)); // => 2
    std::println("{}", dimensions(q));       // => 3
}
```

The nested namespace syntax `namespace geometry::plane`
<sup>C++17</sup> defines `plane` inside `geometry`. A namespace
can be reopened to add related declarations, even in another file.
The **namespace alias** `flat` gives the same namespace a shorter
name with no runtime lookup.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Bringing names into scope

| Form | Effect |
|---|---|
| `std::string s;` | Qualify one use of the type. |
| `using std::string;` | Introduce the name `string` in this scope. |
| `namespace fs = std::filesystem;` | Use a shorter name, as in `fs::path`. |
| `using namespace geometry;` | Include names in unqualified lookup. |

A **using-declaration** introduces a specific name. A **using-directive**
makes names from a namespace participate in unqualified lookup.

Keep broad directives out of the global scope of
[headers](./46-preprocessor-and-headers.md). Every file including the
header would inherit the directive. A later addition to the namespace
could make an unrelated call ambiguous. Prefer qualified names in
interfaces and local aliases for long names.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Argument-dependent lookup

For an unqualified function call, **argument-dependent lookup** (ADL)
<sup>C++98</sup> can add candidates associated with the argument
types. In `dimensions(q)`, the argument has type `geometry::space::Point`.
ADL finds `geometry::space::dimensions` without a using-declaration.

Generic code can write `using std::swap;` followed by `swap(a, b);`.
Ordinary lookup supplies the standard overloads from `<utility>`.
ADL can add a custom overload from the arguments' namespace.
[Overload resolution](./10-functions-and-overloading.md) selects the
best match.

`std::ranges::swap(a, b)` <sup>C++20</sup> from `<concepts>` already
looks for an appropriate custom swap. A resource owner can exchange
handles while leaving the underlying data in place.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping helpers local to a file

An **unnamed namespace**, written `namespace { ... }`, gives helper
names internal linkage. Use it for declarations needed only in one
translation unit.

Avoid unnamed namespaces in shared headers. Each translation unit
would get distinct entities. For a function that must be defined
in a header and shared across files, see
[`inline` and linkage](./11-scope-linkage-and-storage-duration.md#linkage).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [11. Scope, linkage and storage duration][previous] ·
[Contents](./README.md#contents) ·
[13. References](./13-references.md) →

[previous]: ./11-scope-linkage-and-storage-duration.md
