<a id="readme-top"></a>

## Sequence containers

A **sequence container** keeps elements in a position we control.
Start with `std::vector` for a growing collection. Change containers
when a particular operation or lifetime requirement calls for it.

### Choosing a sequence

A position we already hold as an iterator is different from a
position we still need to find. In a list, finding the insertion
point can take longer than inserting the item.

| Container | Layout | Random access | Insertion and removal |
|---|---|---|---|
| `std::array<T, N>` | Contiguous, fixed size | Constant | Size stays `N` |
| `std::vector<T>` | Contiguous for ordinary `T` | Constant | Appending is amortized constant. Middle edits are linear. |
| `std::deque<T>` | Typically separate blocks | Constant | Constant at either end, linear in the middle |
| `std::list<T>` | Doubly linked | Linear traversal | Constant for one element at a known position |
| `std::forward_list<T>` | Singly linked | Linear traversal | Constant for one element after a known predecessor |

Each container has a header with the same name, such as `<vector>`.
`std::vector<bool>` is special. It can pack bits together and give
us a proxy object instead of an ordinary `bool&`.

**Why might a vector beat a list for a search?** Adjacent elements
can arrive in the same cache line. Following links may visit separate
regions of memory. Both searches can still take linear time.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Size and capacity

We know the morning batch has room for three tickets. Reserving
storage lets us append them without reallocating.

`ticket_queue.cpp`

```cpp
#include <print>
#include <vector>

int main()
{
    std::vector<int> tickets;
    tickets.reserve(3);
    std::println("{}", tickets.size()); // => 0

    tickets.push_back(41);
    tickets.push_back(42);
    tickets.push_back(43);
    std::println("{} {}", tickets.front(), tickets.back()); // => 41 43

    std::erase(tickets, 42);
    std::println("{}", tickets.at(1)); // => 43
}
```

| Call | What changes? |
|---|---|
| `reserve(n)` | Ensures capacity for at least `n` elements. Size stays the same. |
| `resize(n)` | Creates or removes elements until size is `n`. |
| `push_back(value)` | Appends a copy or moves a value into the container. |
| `emplace_back(args...)` | Constructs the last element from the arguments. |
| `clear()` | Destroys the elements. A vector retains its capacity. |

Immediately after `reserve(3)`, `tickets[0]` would be out of bounds.
Use `at(i)` for a checked access that throws `std::out_of_range`.
`front()` and `back()` require a nonempty sequence.

<details>
<summary><strong>Under the hood</strong> · What does amortized constant time mean?</summary>

An append can move or copy every element when the vector needs a
larger allocation. Implementations typically grow by a factor so
that many cheap appends fit between expensive ones. Across a long
series of appends, the average cost per append stays bounded.

Reserve once when we know the approximate size. Calling
`reserve(size() + 1)` before every append can defeat that growth
strategy and lead to quadratic work.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Which handles survive an edit?

A pointer, reference or [iterator](./32-iterators.md) into a container
can become invalid when storage moves or elements shift.

| Operation | What becomes invalid? |
|---|---|
| Vector reallocation | All handles into the vector, including the old end iterator. |
| Vector insertion without reallocation | Handles at or after the insertion point, including the old end. |
| Vector erase | Handles at or after the first erased position. |
| Deque insertion at an end | Iterators, including the old end. References to existing elements survive. |
| List or forward list erase | Handles to the erased elements only. |

Reacquire a position after changing the container. If an item can
move to a different index, keep its stable identifier and look it
up again.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [28. Lambdas and function objects](./28-lambdas-and-function-objects.md) · [Contents](./README.md#contents) · [30. Associative and unordered containers](./30-associative-and-unordered-containers.md) →
