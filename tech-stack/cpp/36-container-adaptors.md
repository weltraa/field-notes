<a id='top'></a>

## Container adaptors

A **container adaptor** <sup>C++98</sup> wraps a container and
restricts which element we can take next. The three adaptors below
provide `push`, `pop`, `size`, `empty` and `emplace` <sup>C++11</sup>.

### Choosing the next item

Suppose we insert `5`, `8` and `2` in that order.

| Adaptor | Next element | Read with | Header |
|---|---|---|---|
| `std::stack<int>` | Last inserted, `2`. | `top()` | `<stack>` |
| `std::queue<int>` | First inserted, `5`. | `front()` | `<queue>` |
| `std::priority_queue<int>` | Largest, `8`. | `top()` | `<queue>` |

A queue also exposes its newest element through `back()`. These
adaptors provide no public iterators. If traversal is part of the
interface, a [sequence container](./33-sequence-containers.md) may
be a better fit.

Read or remove an element only when the adaptor is nonempty. `pop()`
returns `void`. Save the value first because a reference to the old top
could dangle or refer to a different value after removal.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Priority order

`std::priority_queue` orders elements with a comparator. The default
puts the largest value first. `std::greater<>` <sup>C++14</sup>
gives smaller values higher priority.

```cpp
#include <functional>
#include <print>
#include <queue>
#include <vector>

int main()
{
    using MinQueue =
        std::priority_queue<int, std::vector<int>, std::greater<>>;

    MinQueue nums;
    nums.push(5);
    nums.push(8);
    nums.push(2);

    while (!nums.empty()) {
        const auto n = nums.top();
        nums.pop();
        std::println("{}", n);
        // => 2
        // => 5
        // => 8
    }
}
```

The adaptor maintains a **heap**. Here each parent is at most as large
as its children. The root holds the minimum and siblings can appear
in either order. Equal priorities have no guaranteed removal order.
Include a sequence number in the comparison if arrival order matters.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Operation costs

Inspecting the next item takes constant time for all three adaptors.

| Adaptor | Default storage | Insertion or removal |
|---|---|---|
| `stack` | `deque` | Constant time. |
| `queue` | `deque` | Constant time. |
| `priority_queue` | `vector` | Logarithmic comparisons plus storage cost. |

A priority queue can restore heap order by adjusting one path.
A growing vector can still reallocate and move all elements.
For a batch of `n` values, the iterator-pair constructor builds a
heap with linear comparisons. Repeated pushes can require
`O(n log n)` comparisons.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [35. Unordered containers](./35-unordered-containers.md) ·
[Contents](./README.md#contents) ·
[37. Iterators](./37-iterators.md) →
