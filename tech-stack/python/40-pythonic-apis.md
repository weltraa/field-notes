<a id="readme-top"></a>

## Pythonic APIs

Start with a call we'd like to write. A customer can ask for the
cost of an order without knowing whether prices come from a file,
a dictionary or a service. What should that call promise?

### Designing a signature

```python
from collections.abc import Iterable, Mapping
from dataclasses import dataclass


@dataclass(frozen=True, slots=True)
class Quote:
    items: int
    cents: int


def quote(
    order: Iterable[str],
    prices: Mapping[str, int],
    *,
    fee: int = 0,
) -> Quote:
    """Return a quote in cents, charging the fee even for an empty order.

    Consume the order once and leave prices unchanged. Raise KeyError
    for an unknown item and ValueError for a negative fee.
    """
    if fee < 0:
        raise ValueError("Negative fee")
    count = 0
    total = fee
    for name in order:
        count += 1
        price = prices.get(name)
        if price is None:
            raise KeyError(name)
        total += price
    return Quote(count, total)


menu = {"tea": 250, "milk": 50}
estimate = quote(iter(["tea", "milk"]), menu, fee=10)
print(estimate)  # => Quote(items=2, cents=310)
print(quote([], menu, fee=10))  # => Quote(items=0, cents=10)
```

| Decision | What it lets the caller do |
|---|---|
| `Iterable[str]` | Supply a list or a one-pass stream. No need to supply a length. |
| `Mapping[str, int]` | Use an ordinary dictionary or a [frozen menu](./11-dictionaries-and-sets.md#hashable-values). |
| `*, fee=0` | Read the option by name and omit it for the common case. |
| `Quote` | Access `result.cents` without remembering a tuple position. |

A caller can pass a [`defaultdict`](./12-sorting-and-specialized-collections.md#counting-and-grouping).
Its subscript can create a price on a miss. Here `get` avoids
that surprise. The price type excludes `None`, so we can use it
to detect absence without rejecting a free item priced at zero.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Mutation and ownership

```python
def discounted(prices, *, cents):
    """Return new prices, keeping each price at or above zero."""
    if cents < 0:
        raise ValueError("Negative discount")
    return {item: max(0, price - cents) for item, price in prices.items()}


menu = {"tea": 250, "water": 0}
sale = discounted(menu, cents=50)
print(sale["tea"], menu["tea"])  # => 200 250
```

Building a new dictionary costs O(n) space. If the calculation
fails halfway, the original dictionary still has its old values.
An in-place alternative could avoid a second table but might leave
a partial update visible to aliases. Give it a name that suggests
a command and follow the convention of `list.sort` by returning
`None` when there's no other useful result.

<details>
<summary><strong>Under the hood</strong> · What if we return a generator instead?</summary>

Returning a generator can avoid allocating a complete result.
It moves computation, exceptions and some reads of mutable input
to iteration time. An error might appear after the caller has
already sent the first few prices. If the generator reads a file,
make sure the [stream](./32-files-and-streams.md) stays open throughout the iteration.
Choosing a return type also chooses when work and cleanup happen.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reporting a failure

| Situation | One possible contract |
|---|---|
| No current promotion is normal | Return `None` and document it. |
| The caller can omit a value or explicitly clear it | Use a [sentinel](./15-functions-and-arguments.md#default-values) for omission. |
| A key is required | Raise `KeyError` with the missing key. |
| A valid type carries an invalid amount | Raise `ValueError` before changing state. |
| A lower-level error needs a domain meaning | [Chain](./18-exceptions.md#raising-and-chaining) a specific exception and preserve the cause. |

`quote` can consume part of its input before an unknown item stops
it. A retry with the same iterator could silently skip earlier items.
If retries matter, accept a reusable sequence or let the caller
supply a function that opens a fresh stream on each attempt.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Evolving a public interface

- Keep public imports stable. A package can re-export a function
  from a private module. `__all__` controls wildcard exports and
  documents a public surface. It doesn't prevent explicit imports.
- A keyword parameter name is part of the API. Use positional-only
  parameters for names that carry no meaning to callers. Add
  optional keyword-only settings without reordering existing inputs.
- Keep cheap attribute reads convenient with a [property](./25-attribute-lookup-and-descriptors.md).
  Give expensive work, I/O and state changes explicit methods.
- Document units, defaults, return values, failures and ownership.
  Include a working call in the docstring when it clarifies a
  boundary. Test public results and failures before changing the
  implementation.
- When replacing a public name, provide a migration path and a
  `DeprecationWarning` with `stacklevel=2` for a direct caller.
  Run tests with warnings visible to catch old uses.

Return to the [API design](./README.md#api-design) examples or check a proposed
optimization with the [performance reading path](./README.md#performance).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [39. Profiling and benchmarking](./39-profiling-and-benchmarking.md) · [Contents](./README.md#contents)
