<a id='top'></a>

## Constructors and destructors

A **constructor** <sup>C++98</sup> establishes an object's initial state.
A **destructor** <sup>C++98</sup> performs cleanup when the object is
destroyed.

### Choosing a starting state

Put natural starting values next to the members with **default member
initializers** <sup>C++11</sup>. When members depend on one another, use a
constructor to establish a valid combination.

```cpp
#include <print>
#include <stdexcept>

struct Cursor {
    unsigned row{};
    unsigned column{};
};

class Interval {
public:
    explicit Interval(unsigned end) : Interval{0, end} {}

    Interval(unsigned begin, unsigned end) : begin_{begin}, end_{end}
    {
        if (begin_ > end_) {
            throw std::invalid_argument{"reversed interval"};
        }
    }

    unsigned size() const
    {
        return end_ - begin_;
    }

private:
    unsigned begin_;
    unsigned end_;
};

int main()
{
    const Cursor cursor{};
    const Interval first{5};
    const Interval middle{2, 5};

    std::println("{} {}", cursor.row, cursor.column); // => 0 0
    std::println("{} {}", first.size(), middle.size()); // => 5 3
}
```

`Cursor` needs no handwritten constructor. `Interval` requires at least
an end position. `explicit` <sup>C++98</sup> permits `Interval{5}` and
prevents implicit conversion from an integer. The one-argument
constructor **delegates** <sup>C++11</sup> to the two-argument constructor,
so both forms share the same validation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Initialization order

The list after `:` initializes bases and members directly. An explicit
member initializer replaces that member's default initializer. In a
delegating constructor, the target constructor is the only entry.

1. The most derived class initializes virtual bases first.
2. Direct nonvirtual bases follow in base declaration order.
3. Nonstatic data members initialize in declaration order.
4. The constructor body runs.

Write the initializer list in that order. If one member needs another's
value, declare the dependency first. Reordering only the list has no
effect. Assigning a string in the body would first construct the member,
then replace its value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Destruction and cleanup

A destructor is named `~T()` for a class `T`. Its body runs before the
members and bases are destroyed in reverse construction order. Local
objects in a block also unwind in reverse construction order.

If an ordinary constructor throws, fully constructed members and bases
are destroyed. The incomplete object's own destructor does not run.
Give each resource to an [owner](./27-memory-management-and-raii.md)
as soon as it is acquired.

Keep destructors safe during error handling. If closing a file can
fail, offer an explicit operation whose result the caller can check.
When members handle cleanup themselves, follow the
[rule of zero](./25-copy-and-move-semantics.md#rules-of-zero-three-and-five).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [19. Structures and classes](./19-structures-and-classes.md) ·
[Contents](./README.md#contents) ·
[21. Encapsulation and access control][next] →

[next]: ./21-encapsulation-and-access-control.md
