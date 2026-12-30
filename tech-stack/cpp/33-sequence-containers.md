<a id='top'></a>

## Sequence containers

A **sequence container** stores elements in an order we control.
Start with `std::vector` for a growing sequence. Choose another layout
when a particular operation or lifetime requirement calls for it.

### Choosing a sequence

Each container has a header with the same name, such as `<vector>`.
The costs below cover single-element operations at a known position.

| Container | Access by index | Insertion and removal |
|---|---|---|
| `std::array` <sup>C++11</sup> | Constant | Size is fixed. |
| `std::vector` <sup>C++98</sup> | Constant | Linear in the middle. |
| `std::deque` <sup>C++98</sup> | Constant | Constant at either end. |
| `std::list` <sup>C++98</sup> | Linear | Constant at a position. |
| `std::forward_list` <sup>C++11</sup> | Linear | Constant after a position. |

- `array` and ordinary `vector` elements are contiguous. A linear scan
  can benefit from adjacent elements sharing cache lines. The
  `vector<bool>` specialization may pack bits and use proxy references.
- A deque typically stores elements in separate blocks. Inserting in
  the middle can move elements and takes linear time in the worst case.
- A list is doubly linked. A forward list is singly linked and supports
  constant-time insertion or erasure **after** a known predecessor.
  Finding a position in either list can take a linear walk.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Size and capacity

A vector's `size()` counts existing elements. Its `capacity()` tells us
how many it can hold before another allocation is necessary.

```cpp
#include <print>
#include <vector>

int main()
{
    std::vector<int> nums;
    nums.reserve(3);
    std::println("{}", nums.size()); // => 0

    nums.push_back(3);
    nums.push_back(5);
    nums.push_back(7);
    std::erase(nums, 5);
    std::println("{} {}", nums.front(), nums.at(1)); // => 3 7
}
```

| Call | Effect on a vector |
|---|---|
| `reserve(n)` | Ensure capacity for at least `n`, leaving size unchanged. |
| `resize(n)` | Add or remove elements to reach size `n`. |
| `push_back(x)` | Append by copying or moving a value. |
| `emplace_back(args...)` <sup>C++11</sup> | Construct the new last item. |
| `std::erase(v, x)` <sup>C++20</sup> | Remove every element equal to `x`. |
| `clear()` | Destroy all elements and retain capacity. |

`reserve` alone creates no elements to index. `at(i)` checks the index
and throws `std::out_of_range` on failure. `front()` and `back()`
require a nonempty container.

Appending takes **amortized constant time**. A reallocation can move
or copy every element, but capacity typically grows geometrically.
Reserve once for an estimated size. Reserving `size() + 1` before
every append can cause repeated reallocations and quadratic work.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Iterator and reference invalidation

A change can invalidate a pointer, reference or
[iterator](./37-iterators.md) into a container. The end iterator
can change even when existing elements stay in place.

- **Vector** reallocation invalidates all handles, including the old
  end. Insertion without reallocation and erasure invalidate positions
  at or after the change, including the old end.
- **Deque** insertion at either end invalidates all iterators.
  References to existing elements survive. A middle insertion or
  middle erasure invalidates both iterators and references.
- **List and forward list** insertion preserves existing positions.
  Erasure invalidates only handles to the erased elements.

Reacquire a position after an invalidating operation. If the element
can move to a different index, keep a stable key and search for it again.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [32. Lambdas and function objects](./32-lambdas-and-function-objects.md) ·
[Contents](./README.md#contents) ·
[34. Associative containers](./34-associative-containers.md) →
