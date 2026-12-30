<a id='top'></a>

## Structures and classes

A `struct` or `class` <sup>C++98</sup> groups data and operations into a
type. Each object has its own nonstatic data members. Member functions
describe what the object can do.

### Returning a record

Transposing a cell exchanges its coordinates. Returning a new cell lets
the caller keep both results and leaves the original unchanged.

```cpp
#include <print>

struct Cell {
    unsigned row{};
    unsigned column{};

    constexpr bool on_diagonal() const
    {
        return row == column;
    }

    constexpr Cell transposed(this Cell self)
    {
        return {.row = self.column, .column = self.row};
    }
};

int main()
{
    constexpr Cell source{.row = 2, .column = 7};
    constexpr auto target = source.transposed();
    static_assert(!source.on_diagonal());

    std::println("{} {}", source.row, source.column); // => 2 7
    std::println("{} {}", target.row, target.column); // => 7 2
}
```

Inside `on_diagonal`, `row` means `this->row`. The implicit `this` pointer
identifies the object before the dot. The trailing `const` allows calls
on a constant cell.

The **explicit object parameter** <sup>C++23</sup> in `transposed` names
that object `self` and takes it by value. There is no implicit `this`
inside this function. For a large record, `this const Record& self`
would borrow the object instead.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Initializing an aggregate

An **aggregate** can receive initial values directly for its elements.
Ordinary member functions do not prevent aggregate initialization.

| Expression | `row` | `column` |
|---|---|---|
| `Cell{}` | 0 | 0 |
| `Cell{2, 3}` | 2 | 3 |
| `Cell{.column = 3}` | 0 | 3 |
| `Cell{.row = 2, .column = 3}` | 2 | 3 |

**Designated initializers** <sup>C++20</sup> name members in declaration
order. Use either named or positional entries in one list. Omitted
members here use their default member initializers.

Field order is part of a public aggregate's interface. Reordering these
fields would silently change `Cell{2, 3}` and invalidate the last named
initializer list. A user-declared constructor, even one declared
`= default`, private data members or virtual functions would each
prevent aggregate initialization for `Cell`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing between `struct` and `class`

| Default | `struct` | `class` |
|---|---|---|
| Member access | `public` | `private` |
| Base class access | `public` | `private` |

Both keywords define class types. Use a `struct` for a simple record
whose fields can vary independently. A `class` with a
[controlled interface](./21-encapsulation-and-access-control.md) can
enforce relationships between fields.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Copying records

`auto second = source;` copies the coordinates. `const auto& same = source;`
binds another name to the original. Copying a `std::string` member copies
its text. Copying a `std::string_view` leaves both records dependent on
the original characters.

Use the type's constructors and assignment operators. A byte copy with
`std::memcpy` can leave two strings trying to free the same storage.
Use `Cell{}` for the default coordinates. Clearing bytes with `std::memset`
bypasses the type's initialization rules.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [18. Type aliases](./18-type-aliases.md) ·
[Contents](./README.md#contents) ·
[20. Constructors and destructors](./20-constructors-and-destructors.md) →
