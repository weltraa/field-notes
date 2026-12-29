<a id="readme-top"></a>

## Iterators

An **iterator** represents a position in a sequence. We can read
through it, advance it or write through it when the sequence allows
that operation. Different iterators support different ways to move.

### Reading a half-open range

The range `[first, last)` starts at `first` and stops just before
`last`. A range is empty when the two positions compare equal.

| Expression | Meaning |
|---|---|
| `items.begin()` | First position, or the end if the sequence is empty |
| `items.end()` | Position just past the last element |
| `*it` | Element at a readable position |
| `it->price` | Member of the current object, when arrow access is supported |
| `++it` | Advance one position |
| `std::ranges::next(it, n, last)` | Return an advanced iterator, stopping at `last` for a positive `n` |

Never dereference the past-the-end iterator. A **sentinel** is
an end marker we can compare with the iterator. It can have a
different type, which lets a range stop on a condition.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Finding an element

Suppose tickets arrive in the order `41`, `44`, `46`. A search that
finds nothing returns the end position. We can check it before
reading the result.

`ticket_search.cpp`

```cpp
#include <algorithm>
#include <array>
#include <iterator>
#include <print>

int main()
{
    constexpr std::array tickets{41, 44, 46};
    const auto it = std::ranges::find(tickets, 44);

    if (it != tickets.end()) {
        std::println("{}", *it); // => 44
        std::println("{}", std::ranges::distance(tickets.begin(), it)); // => 1
    }
}
```

The first element is zero steps away from `begin()`. This makes
the distance to `44` equal to its zero-based index.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Moving through different sequences

| Iterator capability | What it adds | Example |
|---|---|---|
| Input | Read and advance, possibly only once | A stream of numbers |
| Forward | Repeat a traversal with independent iterator copies | `std::forward_list` |
| Bidirectional | Step back with `--it` | `std::list` |
| Random access | Jump with `it + n` in constant time | `std::deque` |
| Contiguous | Adjacent elements have adjacent storage | `std::vector<int>` |

**Output iterators** describe writing. For example,
`std::back_inserter(result)` from `<iterator>` turns each assignment
into a `push_back`. This lets an algorithm append to a sequence
that starts empty.

<details>
<summary><strong>Under the hood</strong> · Is measuring a distance always cheap?</summary>

For our array, subtraction gives the distance directly. A list
iterator must walk from one position to the other. Recomputing the
distance from the beginning at every step can turn a linear walk
into quadratic work. Carry a counter if we need each index.

A single-pass input iterator can consume the underlying stream as
it moves. Asking for the distance first can exhaust the input.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping positions valid

An iterator usually borrows storage from another object. Destroying
the owner or [changing its storage](./29-sequence-containers.md)
can invalidate the position.

- Save the result of `items.erase(it)` to continue at the next
  element in a vector. The old iterator has been invalidated.
- A call such as `std::ranges::find(std::vector{2, 3}, 3)` returns
  `std::ranges::dangling`. The temporary vector would disappear at
  the end of the expression. Give the vector a name first.
- A temporary `std::span` can yield an iterator into longer-lived
  storage. The elements themselves must still outlive its use.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [31. Container adaptors](./31-container-adaptors.md) · [Contents](./README.md#contents) · [33. Algorithms](./33-algorithms.md) →
