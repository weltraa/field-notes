<a id="readme-top"></a>

## Functions and arguments

A function is an object we can call. `subtotal` gives us the
function. `subtotal(250, 3)` gives us the result of a call.

### Parameters and arguments

```python
def subtotal(price, /, quantity=1, *, discount=0):
    """Return the total in cents after a flat discount."""
    return price * quantity - discount


print(subtotal(250))  # => 250
print(subtotal(250, quantity=3, discount=50))  # => 700
print(subtotal(250, 3))  # => 750
```

The **parameters** name the inputs in the definition. The
**arguments** are the objects we supply in a call.

| Position in the definition | How can we pass it? |
|---|---|
| Before `/` | By position only. `subtotal(price=250)` raises `TypeError`. |
| Between `/` and `*` | By position or keyword. Supplying both for one parameter raises `TypeError`. |
| After `*` | By keyword only. `subtotal(250, 3, 50)` raises `TypeError`. |

`return` immediately leaves the function. A bare `return` and
falling off the end both return `None`. `return low, high` returns
one tuple that the caller can [unpack](./4-variables-and-scope.md#assignment-and-unpacking).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What can a call change?

```python
def add_milk(items):
    items.append("milk")
    items = ["water"]
    return items


order = ["tea"]
replacement = add_milk(order)
print(order)  # => ['tea', 'milk']
print(replacement)  # => ['water']
```

Python passes arguments **by assignment**. `items` starts as a
local name for the same list as `order`. The call to `append`
mutates it. Assigning a new list to `items` leaves the caller's
binding alone. A function that promises a fresh list could return
`[*items, "milk"]` at the cost of copying the original references.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Default values

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items


print(add_item("tea"))  # => ['tea']
print(add_item("milk"))  # => ['milk']
```

Default expressions run when `def` executes. Writing `items=[]`
would share one list across calls that omit `items`. Testing
`if not items` would replace even an empty list a caller supplied.

```python
MISSING = sentinel("MISSING")


def label(value=MISSING):
    if value is MISSING:
        return "unchanged"
    return "cleared" if value is None else value


print(label(), label(None), label("tea"))  # => unchanged cleared tea
```

A [sentinel](https://peps.python.org/pep-0661/) distinguishes
omission from passing `None`. Compare it by identity.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Collecting and expanding arguments

```python
def receipt(*items, **prices):
    return sum(prices[name] for name in items)


order = ["tea", "milk", "tea"]
menu = {"tea": 250, "milk": 50}
print(receipt(*order, **menu))  # => 550
```

In the definition, `*items` collects extra positional arguments in
a tuple. `**prices` collects extra keyword arguments in a dictionary.
At the call site, `*` expands an iterable and `**` expands a mapping
with string keys. Duplicate keywords in a call raise `TypeError`.

<details>
<summary><strong>Under the hood</strong> · What gets allocated for a call?</summary>

Each active call needs its own execution state. **CPython** can
pass arguments to many callables in an array with a separate tuple
of keyword names using [vectorcall](https://docs.python.org/3.15/c-api/call.html).
A function that collects arbitrary arguments still exposes a tuple
and dictionary to its body. Here `receipt(order, menu)` with two
ordinary parameters could simply reuse the original containers.

Recursive calls keep earlier calls active. For an unbounded chain
of orders, iterate to avoid growing the call stack and eventually
raising `RecursionError`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [14. Iterators and generators](./14-iterators-and-generators.md) · [Contents](./README.md#contents) · [16. Closures and decorators](./16-closures-and-decorators.md) →
