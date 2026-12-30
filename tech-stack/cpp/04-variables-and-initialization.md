<a id='top'></a>

## Variables and initialization

A variable **declaration** gives a name and a type. With `extern int n;`
we can refer to a variable defined elsewhere. `int n = 3;` also
**defines** the object. **Initialization** establishes its initial state.
Assignment changes an object that already exists.

### Giving an object a value

Introduce each variable when its initial value is available. Give
it its own declaration so the type and initializer are easy to see.

```cpp
#include <print>

int main()
{
    const int width{8};
    const int height{6};
    const int area = width * height;
    std::println("{}", area); // => 48
}
```

- In `int* p, q;` only `p` is a pointer. Separate declarations make
  that distinction visible.
- Use the smallest scope that covers the work. A value needed in
  one branch can be declared there.
- Use `const` when the object should keep its value. Keep a loop
  counter writable when the loop needs to update it.

If `load_items()` returns a vector by value, `const auto items = load_items();`
initializes `items` directly. Declaring an empty vector and assigning later
first constructs the empty vector, then calls an assignment operator.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading the syntax

These are separate declarations of an ordinary automatic local `int`.
The spelling selects an initialization form. That form and the
destination type determine how the initial value is obtained.

| Declaration | Form | Effect |
|---|---|---|
| `int n;` | Default initialization | Indeterminate value |
| `int n{};` | Direct-list initialization | Value-initializes `n` to zero |
| `int n(3);` | Direct initialization | Starts at 3 |
| `int n = 3;` | Copy initialization | Starts at 3 |
| `int n{3};` | Direct-list initialization | Starts at 3 |
| `int n = {3};` | Copy-list initialization | Starts at 3 |

**Default initialization** depends on the type. A class can run its
default constructor. An uninitialized automatic `int` must be assigned
before its value is read. Use **value initialization** when zero is a
meaningful starting value. Empty braces can invoke a constructor for
a class, so they do not guarantee that every member is zero.

Direct and copy initialization <sup>C++98</sup> differ in which
conversions they allow. Direct initialization can call an `explicit`
constructor. Copy initialization with `= expression` excludes those
constructors. The term *copy initialization* describes the syntax.
A copy need not take place.

`Widget item();` declares a function returning `Widget`. Write
`Widget item{};` to define an object.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Aggregate initialization

An **aggregate** can be an array or a class that meets the aggregate
requirements. A simple public record with no declared constructors,
base classes or virtual functions qualifies.

```cpp
#include <print>

struct Point {
    int x;
    int y = 1;
};

int main()
{
    const Point a{2, 3};
    const Point b{.x = 4};
    std::println("{} {}", a.x, a.y); // => 2 3
    std::println("{} {}", b.x, b.y); // => 4 1
}
```

A positional list initializes members in declaration order.
**Designated initializers** <sup>C++20</sup> name members and must
follow that same order. We cannot mix positional and designated
entries in one list.

An omitted member uses its default member initializer if present.
Otherwise an ordinary non-reference member is initialized from
an empty list. An omitted reference needs a default member initializer.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Braces and constructors

**List initialization** <sup>C++11</sup> rejects narrowing conversions.
For example, `int n = 3.9;` discards the fraction, while `int n{3.9};`
is ill-formed.

For a non-aggregate class, a nonempty list gives
`std::initializer_list` constructors priority. Compare these declarations
of a [vector](./33-sequence-containers.md) from `<vector>`.

| Declaration | Contents |
|---|---|
| `std::vector<int> v(3);` | Three zeros |
| `std::vector<int> v{3};` | One element, 3 |
| `std::vector<int> v(3, 5);` | Three copies of 5 |
| `std::vector<int> v{3, 5};` | Two elements, 3 and 5 |

Use parentheses for a size and fill value. In copy-list initialization,
selecting an `explicit` constructor makes the declaration ill-formed.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [03. Fundamental types and limits](./03-fundamental-types-and-limits.md) ·
[Contents](./README.md#contents) ·
[05. Constants and compile-time evaluation][next] →

[next]: ./05-constants-and-compile-time-evaluation.md
