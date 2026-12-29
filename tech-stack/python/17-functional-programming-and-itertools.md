<a id="readme-top"></a>

## Functional programming and itertools

A **higher-order function** accepts a function or returns one.
This lets us keep the rule for calculating a price separate from
how we read, combine or print the results.

### Choosing a transformation

```python
from functools import partial
from operator import mul

double = partial(mul, 2)
prices = [0, 25, 50]
print(list(map(double, prices)))  # => [0, 50, 100]
print([double(p) for p in prices if p > 0])  # => [50, 100]
print(sum(map(mul, prices, [1, 2, 3], strict=True)))  # => 200
```

| Tool | When does it read well? |
|---|---|
| `partial(f, x)` | Fix the first argument once and call the result with the rest. |
| `map(f, items)` | Apply an existing function lazily to each item. |
| `filter(test, items)` | Keep items passing one predicate. `filter(None, items)` drops all false values, including zero. |
| [Comprehension](./13-comprehensions.md) | Give an item a name and combine a test with a calculation. |
| `functools.reduce(f, items, initial)` | Combine an accumulator and the next item into one result. Prefer `sum`, `math.prod`, `any` or `all` when they fit. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Combining results

Imagine a customer has several coupons. Each coupon lowers the
price, but the running total must never go below zero.

```python
from functools import reduce


def apply_coupon(cents, discount):
    """Return the remaining price after one coupon."""
    return max(0, cents - discount)


print(reduce(apply_coupon, [50, 25], initial=250))  # => 175
print(reduce(apply_coupon, [], initial=250))  # => 250
```

`reduce` starts with `250`, passes `250` and `50` to the function,
then passes `200` and `25`. Supplying the initial value also
defines the answer for an empty input. This function is **pure**.
Its result depends only on its inputs and it changes no external
state. A loop is easier to adjust if each coupon needs a separate
line on the receipt.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building a lazy pipeline

```python
from itertools import accumulate, batched, chain, islice, pairwise

orders = chain.from_iterable([[250, 50], [10, 80]])
first = islice(orders, 3)
print(list(accumulate(first)))  # => [250, 300, 310]
print(list(orders))  # => [80]
pairs = batched("ABCDE", 2, strict=False)
print(list(pairs))  # => [('A', 'B'), ('C', 'D'), ('E',)]
print(list(pairwise([1, 4, 9])))  # => [(1, 4), (4, 9)]
```

`islice` advances the underlying iterator. Limit infinite sources
such as `count(1)` before collecting results. Use `batched` to
bound work per call and `strict=True` to reject a short final batch.
`zip_longest` pads a shorter input with `fillvalue`, which defaults
to `None`.

<details>
<summary><strong>Under the hood</strong> · How much does it cost to split a stream?</summary>

`itertools.tee` supplies independent positions over one input.
It buffers items until all copies have passed them. If one copy
runs to the end before the other starts, the buffer can grow to
the size of the input. A list can be simpler for two full passes.
After splitting, consume the copies and leave the original alone.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Grouping neighbors

```python
from itertools import groupby

orders = ["tea", "tea", "milk", "tea"]
runs = [(item, len(list(group))) for item, group in groupby(orders)]
print(runs)  # => [('tea', 2), ('milk', 1), ('tea', 1)]
```

`groupby` groups consecutive equal keys. Each group shares the
source, so consume it before advancing. To combine all tea orders,
sort by the same key first or use [`Counter`](./12-sorting-and-specialized-collections.md#counting-and-grouping)
if only the counts matter. `sum(1 for _ in group)` avoids building
a list just to count a large run.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Remembering a result

```python
from functools import lru_cache


@lru_cache(maxsize=32)
def unit_price(recipe):
    return sum(recipe)


print(unit_price((200, 50)))  # => 250
print(unit_price((200, 50)))  # => 250
print(unit_price.cache_info().hits)  # => 1
```

Use caching for expensive, repeatable calculations with hashable
arguments. Here a tiny sum may cost less than hashing the tuple.
A cache holds references to arguments and results until eviction
or `cache_clear()`. `functools.cache` has no size limit. Avoid
caching a generator, a mutable result meant to be fresh or a
calculation that depends on changing prices outside its arguments.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [16. Closures and decorators](./16-closures-and-decorators.md) · [Contents](./README.md#contents) · [18. Exceptions](./18-exceptions.md) →
