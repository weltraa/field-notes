<a id="readme-top"></a>

## Container adaptors

A **container adaptor** wraps a container and limits the operations
we can perform. The choice determines which item we can take next.

### Choosing the next item

Imagine we receive tickets numbered `5`, `8` and `2`, in that order.

| Adaptor | Next item | Read it with | Header |
|---|---|---|---|
| `std::stack<int>` | `2`, the last one added | `top()` | `<stack>` |
| `std::queue<int>` | `5`, the first one added | `front()` | `<queue>` |
| `std::priority_queue<int>` | `8`, the largest by default | `top()` | `<queue>` |

- A **stack** suits undo history. The latest change comes off first.
- A **queue** suits a waiting line. `back()` also lets us inspect
  the newest arrival.
- A **priority queue** suits work with deadlines. The comparison
  decides which item reaches the top.

All three support `push`, `emplace`, `pop`, `empty` and `size`.
They expose no public iterators. If we need to inspect every item
without removing it, a [sequence](./29-sequence-containers.md)
may fit better.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Serving the earliest deadline

Our jobs are due in 30, 5 and 20 minutes. We want the smallest
number first. `std::greater<>` gives us that ordering.

`deadlines.cpp`

```cpp
#include <functional>
#include <print>
#include <queue>
#include <vector>

int main()
{
    using Deadlines = std::priority_queue<int, std::vector<int>, std::greater<>>;
    Deadlines jobs;

    jobs.push(30);
    jobs.push(5);
    jobs.push(20);

    while (!jobs.empty()) {
        const auto minutes = jobs.top();
        jobs.pop();
        std::println("{}", minutes);
        // => 5
        // => 20
        // => 30
    }
}
```

Read `Deadlines` as three choices. The element is an `int`, the
storage is a vector and the comparison gives smaller numbers
priority. For equal priorities, the adaptor makes no promise about
arrival order. Include a sequence number in the comparison if ties
must be resolved in that order.

**Why read first?** `pop()` removes an element and returns `void`.
Save the value before popping. A reference obtained from `top()`
can dangle or refer to different data after the queue changes.
Reading or popping an empty adaptor is invalid.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What each operation costs

| Adaptor | Default storage | Inspect next | Insert or remove |
|---|---|---|---|
| `stack` | `deque` | Constant | Constant |
| `queue` | `deque` | Constant | Constant |
| `priority_queue` | `vector` | Constant | Logarithmic comparisons, plus the storage operation |

A vector can reallocate when it grows. For a priority queue, a
single insertion that triggers reallocation can therefore move
every stored element.

<details>
<summary><strong>Under the hood</strong> · Does a priority queue sort everything after each insertion?</summary>

The adaptor maintains a **heap**. In a minimum-first heap, each
parent is at most as large as its children. The root is the minimum,
but siblings can appear in either order. Insertion and removal can
restore this rule by adjusting a path through the heap.

For a batch already in a range, the iterator-pair constructor builds
a heap with linear comparisons. Pushing each item separately can
require `n log n` comparisons.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [30. Associative and unordered containers](./30-associative-and-unordered-containers.md) · [Contents](./README.md#contents) · [32. Iterators](./32-iterators.md) →
