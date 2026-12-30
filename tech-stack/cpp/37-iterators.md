<a id='top'></a>

## Iterators

An **iterator** <sup>C++98</sup> represents a position in a sequence.
Its type determines how we can move and whether we can read or write
the element at that position.

### Reading a half-open range

`[first, last)` includes `first` and stops before `last`. If they
compare equal, the range is empty. A **sentinel** <sup>C++20</sup>
marks the end and can have a different type from the iterator.

| Expression | Meaning |
|---|---|
| `items.begin()` | First position, or the end for an empty sequence. |
| `items.end()` | Position past the last element. |
| `*it` | Access the current element. |
| `it->id` | Access a member when arrow syntax is supported. |
| `++it` | Advance to the next position. |

Never dereference the end position. For a nonnegative count `n`,
`std::ranges::next(it, n, last)` <sup>C++20</sup> returns an advanced
iterator, stopping at `last` if it reaches the end first.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Finding an element

A search can return the end position. Check the result before reading
through it. The distance from the beginning gives a zero-based index.

```cpp
#include <algorithm>
#include <array>
#include <iterator>
#include <print>

int main()
{
    constexpr std::array nums{4, 8, 6};
    const auto it = std::ranges::find(nums, 8);

    if (it != nums.end()) {
        const auto index = std::ranges::distance(nums.begin(), it);
        std::println("{} {}", index, *it); // => 1 8
    }
}
```

For an array the distance comes from subtraction. A list iterator
must walk between positions. Computing the distance from the beginning
at every step can make a linear walk quadratic. Carry an index instead.
Measuring a single-pass input this way can consume it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Iterator capabilities

| Capability | Operations | Example |
|---|---|---|
| Input | Read and advance, possibly once. | Stream iterator |
| Forward | Repeat a traversal independently. | `std::forward_list` |
| Bidirectional | Move backward with `--it`. | `std::list` |
| Random access | Jump with `it + n` in constant time. | `std::deque` |
| Contiguous | Adjacent elements in memory. | `std::vector<int>` |

The contiguous iterator concept <sup>C++20</sup> adds a storage
guarantee to random access. **Output iterators** describe writing.
`std::back_inserter(out)` from `<iterator>` turns assignment into
`out.push_back(value)` so an algorithm can append to an empty vector.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping positions valid

Iterators usually borrow storage. Destroying the owner or
[editing it](./33-sequence-containers.md#iterator-and-reference-invalidation)
can invalidate them. A vector's `erase(it)` returns a new iterator to
the following element or the end. Use it to continue the traversal.

For a temporary vector, `std::ranges::find(std::vector{2, 3}, 3)`
returns `std::ranges::dangling` <sup>C++20</sup>. Name the vector first
so it stays alive while using the result.

The **borrowed range** concept tells a range algorithm when it can
return an iterator safely. An lvalue range qualifies, as do some
temporary ranges. For example, an iterator into a temporary `std::span`
can remain valid as long as its elements stay alive and in place.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [36. Container adaptors](./36-container-adaptors.md) ·
[Contents](./README.md#contents) ·
[38. Algorithms](./38-algorithms.md) →
