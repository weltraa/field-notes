<a id="readme-top"></a>

## Structures and classes

Use a `struct` to give related values a name. Use a `class` when
some combinations of values would be invalid and the type needs
to control changes.

### Returning a record

When we transpose a spreadsheet, rows become columns. A **cell**
needs both coordinates. Let's give the operation a name and return
a new cell so we can keep the original.

`grid_cell.cpp`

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

- A **data member** stores part of each object. `row{}` and
  `column{}` each default to zero.
- A **member function** can use the object's data. The trailing
  `const` lets us call `on_diagonal` on a constant cell.
- `this Cell self` names the **explicit object parameter** of
  `transposed`. The object before the dot supplies `self` by
  value. We still write `source.transposed()`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Initializing an aggregate

`Cell` is an **aggregate**. We can initialize its public data
members directly, even though it also has member functions.

| Expression | `row` | `column` |
|---|---|---|
| `Cell{}` | 0 | 0 |
| `Cell{2, 3}` | 2 | 3 |
| `Cell{.column = 3}` | 0 | 3 |
| `Cell{.row = 2, .column = 3}` | 2 | 3 |

Designated initializers like `.column = 3` make similar-looking
arguments easier to distinguish. Keep the designators in declaration
order. Use either named or positional initializers in the same list.

Declaring a constructor, even one declared `= default`, would end
aggregate initialization for this type. Private data members and
virtual functions also rule it out.

**Can we reorder the fields later?** For a public aggregate, field
order is part of the API. Moving `column` before `row` would silently
change the meaning of `Cell{2, 3}`. The call with both designators
above would fail to compile, pointing us to the change.

<details>
<summary><strong>Under the hood</strong> · How does a member function know which row to read?</summary>

In `on_diagonal`, `row` means `this->row`. The implicit `this`
pointer identifies the cell we called the method on. For a
pointer `p` to a cell, `p->row` means `(*p).row`.

In `transposed`, we chose to take the current cell explicitly.
There's no implicit `this` pointer inside that function. Access
members through `self` instead.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing between `struct` and `class`

Both keywords define class types. They differ in two defaults.

| Default | `struct` | `class` |
|---|---|---|
| Access to members | `public` | `private` |
| Access when inheriting from a base | `public` | `private` |

A `Cell` can describe any pair of unsigned coordinates. A spreadsheet
with a fixed size also needs to check that each requested cell falls
within its dimensions. Give the spreadsheet a
[controlled interface](./19-encapsulation-and-access-control.md)
so callers can't bypass those checks.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Copying records

`auto second = source;` creates another cell with its own coordinates.
`const auto& same = source;` gives us another name for the original.
Taking `self` by value copies two small integers. A large record
can instead use `this const Record& self` to borrow the object.

For a record with an owning `std::string`, copying the record also
copies the text. A `std::string_view` member would copy only the
view, leaving both records dependent on the original characters.
Use the type's constructors and assignment operators. A byte copy
with `std::memcpy` can leave two owning strings trying to free the
same storage. Use `Cell{}` to get the default coordinates. Clearing
the bytes of an object with `std::memset` bypasses its initialization
rules.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [16. Enumerations and type aliases](./16-enumerations-and-type-aliases.md) · [Contents](./README.md#contents) · [18. Constructors and destructors](./18-constructors-and-destructors.md) →
