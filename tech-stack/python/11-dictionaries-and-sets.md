<a id="readme-top"></a>

## Dictionaries and sets

Use a **dictionary** to look up a value by key. Use a **set**
when we only need to know whether a value is present. Both
require hashable keys or elements.

### Looking up a key

```python
prices = {"tea": 250, "water": 0}
print(prices["tea"])  # => 250
print(prices.get("water", 100))  # => 0
print(prices.get("lime"))  # => None
print("water" in prices)  # => True
print(prices.setdefault("lime", 50))  # => 50
print(prices.pop("lime"))  # => 50
```

| When a key is missing | What happens? |
|---|---|
| `d[key]` | A plain dictionary raises `KeyError`. |
| `d.get(key, default)` | Returns the default without inserting it. |
| `d.setdefault(key, default)` | Inserts and returns the default. |
| `d.pop(key, default)` | Returns the default. Omit it to raise `KeyError`. |

The default expression runs before the call, even on a hit.
Use [`defaultdict`](./12-sorting-and-specialized-collections.md#counting-and-grouping) to build a value
only when a subscript misses. If `None` is a valid entry, use
`in` or a [sentinel](./15-functions-and-arguments.md#default-values).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Order and views

```python
menu = {"tea": 250, "milk": 50}
names = menu.keys()
saved = list(names)
menu.update(tea=300, ice=10)
print(list(names))  # => ['tea', 'milk', 'ice']
print(saved)  # => ['tea', 'milk']
print(next(iter(menu.items())))  # => ('tea', 300)
print(menu | {"milk": 40})  # => {'tea': 300, 'milk': 40, 'ice': 10}
```

Python guarantees dictionary insertion order. Updating a key
keeps its position. Deleting and reinserting it puts it last.
`next(iter(menu.items()))` reads the first pair without copying
all the entries. See [iterators](./14-iterators-and-generators.md#one-pass-or-many) for empty inputs.
`keys`, `values` and `items` give live views. Make a snapshot
before adding or deleting keys while iterating. `update` changes
the dictionary in place. `|` builds a new one, with the right
side winning on duplicate keys.

<details>
<summary><strong>Under the hood</strong> · How does a hash lead to a value?</summary>

**CPython** uses a hash table. In a typical combined dictionary,
a sparse array of indices points into a compact sequence of entries.
The hash chooses a starting position. A collision can make the
search probe more positions and check equality. Keeping entries
in insertion order also makes ordered iteration possible. Instance
dictionaries can share a table of keys and keep separate values.

With well-distributed, inexpensive hashes and comparisons, lookups
average O(1). A resize or a search through many collisions can
cost O(n). Unused slots and indices buy faster searches at the
cost of memory. Deleting many keys can leave spare storage.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Set operations

```python
requested = {"tea", "milk", "ice"}
available = {"tea", "ice", "lime"}
print(sorted(requested & available))  # => ['ice', 'tea']
print(sorted(requested - available))  # => ['milk']
print(sorted(requested ^ available))  # => ['lime', 'milk']
print(len(requested | available))  # => 4
print(requested <= available)  # => False
```

`&` takes the intersection, `-` the difference, `^` the symmetric
difference and `|` the union. `<=` tests for a subset. Use
`add` to insert one item, `update` to add several and `discard`
to ignore a missing item. `remove` raises `KeyError` on a miss.

Sets have no guaranteed iteration order. Use `sorted` for a
predictable display or `list(dict.fromkeys(items))` to keep the
first occurrence of each item in input order. **CPython** stores
set elements and hashes in a sparse table. Membership has the
same average and worst-case bounds as dictionary lookup.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Hashable values

```python
order = frozendict(item="tea", extras=frozenset(["ice", "milk"]))
counts = {order: 2}
print(counts[frozendict(extras=frozenset(["milk", "ice"]), item="tea")])
# => 2
numbers = [1, True, 1.0]
print(len(set(numbers)))  # => 1
```

A hash must stay stable for the object's lifetime. Equal hashable
objects must have the same hash. The three numbers above count as
one key. A `frozenset` is an immutable set. A [`frozendict`](https://peps.python.org/pep-0814/) fixes
the key-value associations and can itself be hashed if all its
values are hashable. A list inside it could still change. See
[custom equality and hashing](./24-special-methods.md#equality-and-hashing).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. Lists, tuples and ranges](./10-lists-tuples-and-ranges.md) · [Contents](./README.md#contents) · [12. Sorting and specialized collections](./12-sorting-and-specialized-collections.md) →
