<a id="readme-top"></a>

## Operator overloading

An overloaded operator gives a familiar symbol a meaning for a
user-defined type. Use it when we can predict what the expression
means. Adding two daily sales counts is a natural use of `+`.

### Combining values

We want `morning + afternoon` to leave both inputs unchanged.
We also want `running += afternoon` when maintaining a running total.

`sales_tally.cpp`

```cpp
#include <print>

struct Tally {
    unsigned counter{};
    unsigned online{};

    constexpr Tally& operator+=(const Tally& other)
    {
        counter += other.counter;
        online += other.online;
        return *this;
    }

    friend constexpr Tally operator+(Tally left, const Tally& right)
    {
        left += right;
        return left;
    }

    constexpr bool operator==(const Tally&) const = default;
};

int main()
{
    constexpr Tally morning{.counter = 3, .online = 2};
    constexpr Tally afternoon{.counter = 4, .online = 1};
    constexpr auto day = morning + afternoon;

    static_assert(day == Tally{7, 3});
    std::println("{} {}", day.counter, day.online); // => 7 3
    std::println("{}", morning.counter);           // => 3
}
```

These small counts fit in `unsigned`. For a total that might exceed
the type's range, use a checked operation if wrapping is unacceptable.

| Expression | Function used | Result |
|---|---|---|
| `running += other` | `running.operator+=(other)` | A reference to the updated object |
| `left + right` | `operator+(left, right)` | An independent value |
| `left == right` | `left.operator==(right)` | A boolean |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### One implementation of addition

`operator+=` contains the arithmetic. It returns `*this` by reference,
so another operation can use the updated object. `operator+` takes
its left operand **by value** and updates only that local value.

For this small record, copying the left operand means copying two
integers. For a type that owns a large buffer, passing a temporary
as the left operand can let the operation reuse that buffer.

<details>
<summary><strong>Under the hood</strong> · Why does a function inside the class take two operands?</summary>

A function first declared as a `friend` here is a **nonmember**.
There is no implicit `this`. Both operands are explicit parameters.
For `morning + afternoon`, argument-dependent lookup finds the
function through the `Tally` arguments. This pattern is often called
a *hidden friend*.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Equality and ordering

A defaulted equality operator compares corresponding bases and
members, stopping at the first difference. With the definition above
we can also write `morning != afternoon`.

**Would a cache change equality?** Suppose we store a total the
first time someone asks for it. A defaulted `==` would compare
that field too. Two tallies with identical counts could now compare
unequal. If the counts define the value, compare just `counter`
and `online` in a custom `operator==`.

When a type has a natural order, include `<compare>` and consider
`auto operator<=>(const Seat&) const = default;` inside `Seat`.

- For integer fields `row` and `number`, declared in that order,
  C++ compares rows first and seat numbers only when rows match.
- Relational expressions such as `a < b` can use `<=>`. A defaulted
  `<=>` also supplies equality when we haven't declared it separately.
- A tally could be ordered by total sales or by online sales.
  Pass a named comparison to [a sorting algorithm](./33-algorithms.md)
  when the right order depends on the question.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Limits on operators

We can't invent a new symbol or change precedence. For an ordinary
binary operator such as `+`, at least one operand must have class or
enumeration type. Overloading `&&` and `||` loses the built-in
short-circuit behavior. Prefer an explicit function if the operation
has surprising effects.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [20. Inheritance and polymorphism](./20-inheritance-and-polymorphism.md) · [Contents](./README.md#contents) · [22. Value categories and move semantics](./22-value-categories-and-move-semantics.md) →
