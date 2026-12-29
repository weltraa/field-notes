<a id="readme-top"></a>

## Sorting and specialized collections

A list works well for a batch of orders. A line that serves the
oldest order first and a line that serves the most urgent order
first call for different operations.

### Sorting by a field

```python
from operator import itemgetter

orders = [("tea", 3), ("milk", 1), ("ice", 3)]
by_size = sorted(orders, key=itemgetter(1), reverse=True)
print(by_size)  # => [('tea', 3), ('ice', 3), ('milk', 1)]
orders.sort()
print(orders[0])  # => ('ice', 3)
```

`sorted` accepts an iterable and builds a new list. `list.sort`
reorders the original and returns `None`. Both sorts are **stable**.
Tea stays ahead of ice when the sizes tie, even in reverse order.
Without a key, tuples compare corresponding fields from the left.

<details>
<summary><strong>Under the hood</strong> · How often do we calculate the key?</summary>

Once per input item on a successful sort. `itemgetter(1)` picks
the second field. Even if a pair is compared many times we don't
need to extract the field again.

**CPython** detects ordered runs and merges them. Comparisons
can take O(n) for already sorted data and O(n log n) in the worst
case. Even an in-place sort can need O(n) temporary storage for
keys and merging. Use `min` or `max` for a single extreme in one
pass.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Queues and stacks

```python
from collections import deque

line = deque([41, 42])
line.append(43)
print(line.popleft())  # => 41
print(line.pop())  # => 43

recent = deque(["tea", "ice"], maxlen=2)
recent.append("milk")
print(list(recent))  # => ['ice', 'milk']
```

Use list `append` and `pop` for a last-in, first-out stack. A
`deque` adds and removes at either end in O(1) time in CPython.
Its linked blocks avoid shifting a whole list. Indexing the middle
can take O(n). A full bounded deque drops an item from the other
end on append. For workers that should wait for space, use
[`queue.Queue`](./35-threads-and-the-gil.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting and grouping

```python
from collections import Counter, defaultdict

orders = ["tea", "milk", "tea"]
counts = Counter(orders)
print(counts.most_common(1), counts["ice"])  # => [('tea', 2)] 0

positions = defaultdict(list)
for index, item in enumerate(orders):
    positions[item].append(index)
print(positions["tea"])  # => [0, 2]
print(positions.get("ice"), "ice" in positions)  # => None False
```

A missing `Counter` subscript reads as zero. A missing
`defaultdict` subscript calls the factory and stores the result.
Pass `list`, so each new key gets its own list. `get` bypasses
the factory. Keeping every position takes space for all orders.
Counting needs one entry per distinct name.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Ordered searches and priorities

```python
from bisect import bisect_left
from heapq import heapify, heappop, heappush

prices = [100, 250, 250, 400]
print(bisect_left(prices, 250))  # => 1
line = [(3, "tea"), (1, "milk")]
heapify(line)
heappush(line, (2, "ice"))
print(heappop(line))  # => (1, 'milk')
```

`bisect_left` finds the first insertion point in O(log n)
comparisons. Inserting into the middle of a list still takes O(n).
A heap keeps the minimum at index zero without sorting everything.
`heapify` takes O(n). A push or pop does O(log n) heap work.
For equal priorities, add a sequence number before the item so
ties follow arrival order and never compare unrelated objects.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Dictionaries and sets](./11-dictionaries-and-sets.md) · [Contents](./README.md#contents) · [13. Comprehensions](./13-comprehensions.md) →
