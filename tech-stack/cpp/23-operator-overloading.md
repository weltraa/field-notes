<a id='top'></a>

## Operator overloading

**Operator overloading** <sup>C++98</sup> defines how an existing operator
works with a user-defined type. Preserve the meaning callers expect from
the built-in operation.

### Combining values

Keep the arithmetic in `operator+=` and express `operator+` in terms of
it. The first updates an object. The second returns an independent value.

```cpp
#include <print>

struct Counts {
    unsigned reads{};
    unsigned writes{};

    constexpr Counts& operator+=(const Counts& other)
    {
        reads += other.reads;
        writes += other.writes;
        return *this;
    }

    friend constexpr Counts operator+(Counts left, const Counts& right)
    {
        left += right;
        return left;
    }

    constexpr bool operator==(const Counts&) const = default;
};

int main()
{
    constexpr Counts first{3, 2};
    constexpr Counts second{4, 1};
    constexpr auto sum = first + second;

    static_assert(sum == Counts{7, 3});
    std::println("{} {}", sum.reads, sum.writes); // => 7 3
    std::println("{}", first.reads);              // => 3
}
```

`operator+=` returns `*this` by reference so the updated object can
participate in another operation. `operator+` takes its left operand
by value. A temporary can supply reusable storage for a larger type.
Check for overflow before adding if unsigned wraparound is unacceptable.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Hidden friends

The `friend` definition of `operator+` declares a nonmember function
with two explicit operands and no `this` pointer. Argument-dependent
lookup finds it through the `Counts` operands. This pattern is called
a **hidden friend**.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Equality and ordering

A defaulted `operator==` <sup>C++20</sup> compares corresponding bases
and members, stopping at the first difference. `a != b` can use the
same equality test. Adding a cache field would affect that comparison.
Write a custom equality operator if only the counts define the value.

For a natural order, include `<compare>` and consider
`auto operator<=>(const Point&) const = default;` <sup>C++20</sup>.
For integer fields `x` and `y`, declared in that order, the comparison
checks `x` first and `y` only on a tie. Relational expressions such as
`a < b` can use `<=>`. A defaulted `<=>` also supplies equality if none
was declared separately.

When the order depends on the question, pass a named comparison to a
[sorting algorithm](./38-algorithms.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Limits on operators

Overloading preserves precedence and cannot introduce a new symbol.
For a binary arithmetic operator such as `+`, at least one operand must
have class or enumeration type. Overloaded `&&` and `||` evaluate both
operands. Use a named function when the effects would surprise callers.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [22. Inheritance and polymorphism](./22-inheritance-and-polymorphism.md) ·
[Contents](./README.md#contents) ·
[24. Value categories](./24-value-categories.md) →
