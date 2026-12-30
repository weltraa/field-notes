<a id='top'></a>

## Algorithms

The standard **algorithms** in `<algorithm>` <sup>C++98</sup> name
operations on sequences. Choose one that does only the work needed
for the result. Finding the smallest element takes a single scan and
leaves the input order intact.

### Choosing by result

These calls use `std::ranges` <sup>C++20</sup>. They accept a whole
range or an iterator and a sentinel.

| Algorithm | Result |
|---|---|
| `contains(r, x)` <sup>C++23</sup> | Whether any element equals `x`. |
| `any_of(r, test)` | Whether any element passes the test. |
| `find_if(r, test)` | First matching position or the end. |
| `count_if(r, test)` | Number of matches after a full scan. |
| `min_element(r)` | First minimum position or the end. |
| `transform(r, out, f)` | Final input and output positions. |
| `fold_left(r, init, f)` <sup>C++23</sup> | Accumulated value. |

`any_of` can stop at the first match. For `transform`, provide enough
writable elements or an [output iterator](./37-iterators.md) such as
`std::back_inserter(out)`. Reserving vector capacity creates no
elements to overwrite.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparing by a field

A **projection** <sup>C++20</sup> selects what the comparison sees.
The resulting iterator still gives access to the entire record.

```cpp
#include <algorithm>
#include <array>
#include <print>

struct Sample {
    int id;
    int value;
};

int main()
{
    constexpr std::array data{Sample{1, 8}, Sample{2, 3}, Sample{3, 5}};
    const auto it = std::ranges::min_element(data, {}, &Sample::value);
    if (it != data.end()) {
        std::println("{} {}", it->id, it->value); // => 2 3
    }

    const auto sum = std::ranges::fold_left(
        data, 0LL, [](long long total, const Sample& item) {
            return total + item.value;
        });
    std::println("{}", sum); // => 16
}
```

`{}` selects the default comparison. The pointer to member
`&Sample::value` supplies the projection. Passing it directly keeps
the operation visible to the compiler.

`fold_left` passes each result to the next call in input order. The
lambda needs no external counter or intermediate collection. The
initial value `0LL` and the parameter make the accumulator a `long long`.
For empty input this fold yields zero. Check that all intermediate
results fit the chosen type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Ordering and searching

| Goal | Algorithm | Comparisons for `n` elements |
|---|---|---|
| One minimum | `min_element` | `n - 1` when nonempty. |
| One position in sorted order | `nth_element` | Linear on average. |
| Full ordering | `sort` | `O(n log n)`. |
| First position at a boundary | `lower_bound` | Logarithmic. |

`sort` and `nth_element` rearrange writable random-access ranges.
Use `stable_sort` to preserve the relative order of equivalent items.
To keep the original array intact, start with `auto sorted = data;` and
call `std::ranges::sort(sorted, {}, &Sample::value)`.

Comparators must define a **strict weak ordering**. Use `a < b` for
integers. With `a <= b` an element would precede itself. Keep the same
ordering and projection for a binary search on the sorted sequence.

`lower_bound` can still need linear iterator movement on a linked list.
For a [map or set](./34-associative-containers.md), prefer its member
`lower_bound`, which uses the container's search structure.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [37. Iterators](./37-iterators.md) ·
[Contents](./README.md#contents) ·
[39. Ranges and views](./39-ranges-and-views.md) →
