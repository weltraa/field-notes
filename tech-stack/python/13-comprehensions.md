<a id="readme-top"></a>

## Comprehensions

A **comprehension** describes the items we want in a new collection.
Read the `for` and `if` clauses from left to right, then look at
the expression at the front to see what we keep.

### Selecting and transforming

```python
orders = [("tea", 2), ("milk", 0), ("tea", 3)]
cups = [count for _, count in orders if count > 0]
names = {name for name, _ in orders}
latest = {name.upper(): count for name, count in orders}
print(cups)  # => [2, 3]
print(sorted(names))  # => ['milk', 'tea']
print(latest)  # => {'TEA': 3, 'MILK': 0}
```

The list keeps duplicates and order. The set keeps distinct names.
The dictionary keeps the last count for each name. To add the
counts use a [counter](./12-sorting-and-specialized-collections.md#counting-and-grouping) and a loop.

| Expression | Result |
|---|---|
| `[n for n in counts if n]` | Skip zero counts. |
| `[n if n else 1 for n in counts]` | Replace each zero with one. |
| `[[] for _ in range(3)]` | Build three independent lists. |
| `(n * 2 for n in counts)` | Produce values on demand. Use `tuple(...)` to collect them. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Flattening one level

```python
batches = [[1, 2], [], [3, 4]]
print([*batch for batch in batches])  # => [1, 2, 3, 4]
print([n for batch in batches for n in batch if n % 2])  # => [1, 3]

edits = [{"tea": 2}, {"tea": 4, "milk": 1}]
print({**edit for edit in edits})  # => {'tea': 4, 'milk': 1}
```

[Unpacking](https://peps.python.org/pep-0798/) with `*` contributes
the items from each batch. `**` contributes the
entries from each mapping. Use nested `for` clauses when each
inner item needs its own test. A regular loop is easier to follow
when we need to handle errors or perform several actions per item.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### When does the work happen?

```python
price = 250
prices = [price * 2 for price in (10, 20)]
print(price, prices)  # => 250 [20, 40]

cups = [2, 3]
totals = (price * count for count in cups)
price = 300
print(sum(totals))  # => 1500
```

The list comprehension runs immediately. Its loop variable stays
local to the comprehension. A generator expression evaluates the
leftmost iterable expression immediately and calculates each
product when asked. Both products use the new price. See
[generators](./14-iterators-and-generators.md) for what happens on a second pass.

<details>
<summary><strong>Under the hood</strong> · Does a comprehension need another function call?</summary>

The language gives loop variables their own scope. **CPython**
can [inline comprehensions](https://peps.python.org/pep-0709/)
for lists, sets and dictionaries, saving and restoring a previous
binding. It can append directly to the result. A result list of
`k` elements still needs `k` slots. A generator retains execution
state and its inputs but can feed `sum` without that output list.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Sorting and specialized collections](./12-sorting-and-specialized-collections.md) · [Contents](./README.md#contents) · [14. Iterators and generators](./14-iterators-and-generators.md) →
