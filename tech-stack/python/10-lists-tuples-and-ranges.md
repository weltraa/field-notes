<a id="readme-top"></a>

## Lists, tuples and ranges

Choose a `list` when we expect to edit a sequence, a `tuple` for
a fixed group of values and a `range` for regularly spaced integers.

### Positions and slices

```python
items = ["tea", "milk", "ice", "lime"]
print(items[0], items[-1])  # => tea lime
print(items[1:3])  # => ['milk', 'ice']
print(items[::2])  # => ['tea', 'ice']
print(items[::-1])  # => ['lime', 'ice', 'milk', 'tea']
print(items[8:])  # => []
```

`start:stop:step` includes the start and excludes the stop.
Missing bounds depend on the direction. A zero step raises
`ValueError`. Slices clip out-of-range bounds. A single missing
position such as `items[8]` raises `IndexError`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Editing a list

```python
line = ["tea"]
line.append("milk")
line.extend(["ice", "lime"])
line[1:3] = ["water"]
print(line.pop())  # => lime
print(line)  # => ['tea', 'water']
```

| Operation on `n` items | Typical CPython cost | What changes? |
|---|---|---|
| `len(a)`, `a[i]`, `a[i] = x` | O(1) | Read the length or access one slot. |
| `a.append(x)`, `a.pop()` | O(1) amortized | Add or remove one item at the end. |
| `a.extend(values)` | O(k) amortized | Append `k` items. `extend("tea")` adds three letters. |
| `a.insert(0, x)`, `a.pop(0)` | O(n) | Shift the remaining references. Use a [deque](./12-sorting-and-specialized-collections.md#queues-and-stacks) for a line. |
| `x in a`, `a.remove(x)` | O(n) worst case | Search for the first match. `remove` raises `ValueError` on a miss. |
| `a[i:j]` | O(k) | Allocate a list of `k` references. |

These costs assume constant-time comparisons and exclude work
done by user callbacks. `append` and `extend` return `None`.
Assigning `line = line.append(item)` would lose our list binding.

<details>
<summary><strong>Under the hood</strong> · What happens when the list fills up?</summary>

**CPython** keeps references in a contiguous array. The objects
they point to can live elsewhere. The array has a length in use
and a capacity. Growing it can move all `n` references. Reserving
a little extra room spreads this cost over many appends, which is
why appending `n` items takes O(n) total time.

```python
rows = [[]] * 2
rows[0].append("tea")
print(rows)  # => [['tea'], ['tea']]

orders = [[] for _ in range(2)]
orders[0].append("tea")
print(orders)  # => [['tea'], []]
```

Repetition copies references. The [comprehension](./13-comprehensions.md) evaluates
`[]` twice and creates independent rows.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Tuples and ranges

```python
single = ("tea",)
order = "tea", 3
item, cups = order
print(len(single), item, cups)  # => 1 tea 3

tickets = range(10, 20, 2)
print(tickets[-1], 13 in tickets)  # => 18 False
print(tickets[1:3])  # => range(12, 16, 2)
```

The comma makes a one-item tuple. `("tea")` is a string.
A tuple fixes its references. It can be a [dictionary key](./11-dictionaries-and-sets.md)
only if all its items are hashable. **CPython** stores the slots
in the tuple allocation and needs no spare capacity for appends.

`range` stores a small number of integers regardless of how many
values we can visit. It computes an indexed value using arithmetic.
Slicing returns another range. `list(tickets)` allocates slots for
every value. Use `reversed(tickets)` for one backward pass.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Binary data](./9-binary-data.md) · [Contents](./README.md#contents) · [11. Dictionaries and sets](./11-dictionaries-and-sets.md) →
