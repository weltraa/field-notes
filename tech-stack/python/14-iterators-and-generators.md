<a id="readme-top"></a>

## Iterators and generators

An **iterable** can supply an iterator. An **iterator** remembers
where we are in a traversal. A list can give us a fresh iterator
each time. A well-behaved iterator returns itself.

### One pass or many?

```python
orders = ["tea", "milk"]
line = iter(orders)
print(iter(line) is line)  # => True
print(next(line))  # => tea
print(list(line))  # => ['milk']
print(next(line, "closed"))  # => closed
print(list(orders))  # => ['tea', 'milk']
```

`next(line)` raises `StopIteration` at the end unless we supply
a default. An exhausted iterator stays exhausted. Even a membership
test can consume items up to and including a match.

```python
orders = iter(["tea", "milk", "ice"])
print("milk" in orders)  # => True
print(list(orders))  # => ['ice']
```

If a validation pass must leave all the orders available, ask
for a fresh iterable, store a list or validate each item as we
process it. A list costs memory up front. Checking as we go can
leave work partially done when a later item fails.

<details>
<summary><strong>Under the hood</strong> · How does a loop find the next item?</summary>

A `for` loop obtains an iterator with `iter`. It asks for successive
items and stops when the iterator signals `StopIteration`. A custom
iterator supplies `__iter__` returning itself and `__next__` for
this step. An iterable can simply return another object's iterator.

```python
class Menu:
    def __iter__(self):
        return iter(("tea", "milk"))


menu = Menu()
print(list(menu), list(menu))  # => ['tea', 'milk'] ['tea', 'milk']
```

`iter` also supports an older sequence protocol by requesting
integer indices starting at zero until `IndexError`. A
[sequence](./24-special-methods.md) can implement that protocol with `__getitem__`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Suspending a function

```python
def running_totals(prices):
    total = 0
    for price in prices:
        total += price
        yield total


totals = running_totals([250, 50, 10])
print(next(totals))  # => 250
print(next(totals))  # => 300
print(list(totals))  # => [310]
```

Calling a **generator function** creates an iterator. Execution
starts on the first request. `yield` hands back a value and
suspends the function with its local bindings and position intact.
Here one running sum suffices, but the input list stays reachable.
An exception in the body reaches the caller consuming the generator.

Use `return` to finish early. Raising `StopIteration` inside the
body would turn into `RuntimeError` if it escaped.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Delegating to another iterator

```python
def all_orders(batches):
    for batch in batches:
        yield from batch


stream = all_orders([["tea"], [], ["milk", "ice"]])
print(next(stream))  # => tea
print(list(stream))  # => ['milk', 'ice']
```

`yield batch` would produce a list each time. `yield from batch`
passes through its individual items. It also forwards generator
operations such as `send` and `close` when supported.

| Call on a generator `g` | What happens? |
|---|---|
| `next(g)` | Start or resume with `None`. |
| `g.send(value)` | Resume a suspended `yield` expression with a value. Start with `next(g)` first. |
| `g.throw(error)` | Raise an exception at the suspension point. |
| `g.close()` | Ask the generator to finish, allowing `finally` blocks to run. |

A `break` can leave a generator suspended. If it owns a file, use
[`closing`](./19-context-managers.md) or keep the file's `with` around the whole loop.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Walking inputs together

```python
items = ["tea", "milk"]
prices = [250, 50]
pairs = zip(items, prices, strict=True)
print(list(enumerate(pairs, 1)))  # => [(1, ('tea', 250)), (2, ('milk', 50))]
```

`zip` stops at the shortest input by default. `strict=True`
raises `ValueError` when iteration detects different lengths.
If missing positions are expected, [`zip_longest`](./17-functional-programming-and-itertools.md) can fill them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [13. Comprehensions](./13-comprehensions.md) · [Contents](./README.md#contents) · [15. Functions and arguments](./15-functions-and-arguments.md) →
