<a id="readme-top"></a>

## Algorithms

An **algorithm** names an operation on a sequence. If we need the
cheapest drink, asking for the minimum makes it clear that we can
leave the rest of the drinks in their original order.

### Choosing by result

The following algorithms live in `std::ranges` and are declared
in `<algorithm>`. Use the whole range when we want to include
every element.

| Question or task | Call | Result |
|---|---|---|
| Is this item present? | `contains(items, value)` | A `bool` |
| Does anything pass the test? | `any_of(items, test)` | A `bool`. The search can stop at the first match. |
| Where is the first match? | `find_if(items, test)` | An iterator, possibly the end |
| How many pass? | `count_if(items, test)` | A count after a full scan |
| Which item is smallest? | `min_element(items)` | An iterator, or the end for empty input |
| Transform each item into an output | `transform(items, out, function)` | Final input and output positions |
| Combine all items in order | `fold_left(items, initial, step)` | The final accumulated value |

`out` must refer to enough writable space or to an
[output iterator](./32-iterators.md) such as `std::back_inserter`.
Reserving vector capacity alone creates no elements to overwrite.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparing by a field

A **projection** tells an algorithm which part of each object to
inspect. We want the lowest price, but we still need the drink's
name to print the result.

`cheapest_drink.cpp`

```cpp
#include <algorithm>
#include <array>
#include <print>
#include <string_view>

struct Drink {
    std::string_view name;
    int cents;
};

int main()
{
    constexpr std::array menu{
        Drink{"coffee", 320},
        Drink{"tea", 180},
        Drink{"milk", 220}
    };

    const auto cheapest = std::ranges::min_element(menu, {}, &Drink::cents);
    std::println("{}", cheapest->name); // => tea

    const auto total = std::ranges::fold_left(menu, 0, [](int sum, const Drink& drink) {
        return sum + drink.cents;
    });
    std::println("{}", total); // => 720
}
```

- `{}` selects the default comparison. `&Drink::cents` is a pointer
  to a member. Each comparison sees prices, and the returned
  iterator still refers to a whole `Drink`.
- The menu above is known to be nonempty. For a menu read from
  a file, check `cheapest != menu.end()` before using `->`.
- `fold_left` starts with zero and visits the menu in order.
  The running totals are 320, 500 and 720. For an empty range
  we get the initial value here.

<details>
<summary><strong>Under the hood</strong> · Where does the running total live?</summary>

The fold carries the result of one call into the next. The lambda
takes its inputs explicitly and returns the new total. It needs
no reference to an outside variable and builds no intermediate
list of prices.

Choose an initial value that can hold the total. For a larger
order, `0LL` and a `long long` accumulator parameter give us a
wider range on many systems. Still check the expected bounds.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Ordering and searching

| Need | Choose | Cost for `n` elements |
|---|---|---|
| One minimum | `std::ranges::min_element` | `n - 1` comparisons for nonempty input |
| One position in sorted order | `std::ranges::nth_element` | Linear on average |
| All elements sorted | `std::ranges::sort` | On the order of `n log n` comparisons |
| Locate an insertion point in sorted data | `std::ranges::lower_bound` | Logarithmic comparisons |

`nth_element` and `sort` rearrange a writable range. To sort
a copy of the menu, start with `auto sorted = menu;` and call
`std::ranges::sort(sorted, {}, &Drink::cents)`. Use `stable_sort`
when equivalent items must keep their original order.

A comparator must impose a **strict weak ordering**. For prices,
use `a.cents < b.cents`. With `<=`, an item would come before
itself. Use the same ordering and projection for a subsequent
binary search. On a linked list, reaching each midpoint still
costs iterator steps. For an ordered map, prefer its member
`lower_bound`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [32. Iterators](./32-iterators.md) · [Contents](./README.md#contents) · [34. Ranges and views](./34-ranges-and-views.md) →
