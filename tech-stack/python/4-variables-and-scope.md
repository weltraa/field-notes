<a id="readme-top"></a>

## Variables and scope

A **namespace** associates names with objects. A **scope** is the
region of code where we can use a name directly. We can have a
local `price` and a module-level `price` in the same file.

### Assignment and unpacking

```python
item, price = "tea", 250
low, high = 5, 2
low, high = high, low
print(item, price, low, high)  # => tea 250 2 5

first, *middle, last = range(5)
print(first, middle, last)  # => 0 [1, 2, 3] 4
```

Python evaluates the right side before assigning to the targets
from left to right. Unpacking requires a matching number of values.
One starred target can collect the rest into a new list, even if
the source is a range. An infinite source would never finish.

`price = 250` binds a name. `order.price = 250` writes an
[attribute](./25-attribute-lookup-and-descriptors.md). `order["price"] = 250` asks an object to set an
item. The last two can run code supplied by the object's type.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Looking up a name

For an ordinary function, remember **LEGB**. Start in the nearest
scope that defines the name.

| Scope | Example below |
|---|---|
| **L**ocal | `cups`, a parameter of `total` |
| **E**nclosing functions | `price`, a parameter of `quote` |
| **G**lobal | `FEE`, in this module |
| **B**uilt-ins | `sum`, supplied by Python |

```python
FEE = 25


def quote(price):
    def total(cups):
        return sum((price * cups, FEE))

    return total(3)


print(quote(250))  # => 775
```

Each module has its own globals. Avoid names such as `sum` or
`list` for variables that would hide a built-in. `if`, `for` and
`with` don't introduce a local scope. A [comprehension](./13-comprehensions.md)
keeps its loop variable separate.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Local names and rebinding

```python
count = 3


def reset(clear):
    if clear:
        count = 0
    return count


try:
    print(reset(False))
except UnboundLocalError:
    print("No local count yet")  # => No local count yet
```

**Why didn't we get `3`?** A binding anywhere in the function
makes `count` local throughout the function unless we declare
otherwise. The branch that binds it never ran. A name missing
from all enclosing scopes would give us `NameError`.

- Pass the starting count in and return the new count when possible.
- `global count` directs assignment to this module's namespace.
- `nonlocal count` reuses the nearest existing binding in an
  enclosing function. See [a ticket counter](./16-closures-and-decorators.md#keeping-state).
- Changing a list with `append` needs neither declaration. Assigning
  with `+=` still binds the target.

```python
number = 40


def issue():
    global number
    number += 1
    return number


print(issue(), issue())  # => 41 42
print(number)  # => 42
```

Here every call updates one module variable. To give two counters
independent starting points, keep `number` in a [closure](./16-closures-and-decorators.md#keeping-state)
or on an [instance](./22-classes-and-instances.md#creating-an-instance).

<details>
<summary><strong>Under the hood</strong> · Where does a class body fit?</summary>

A class body builds a namespace. An ordinary method skips that
namespace when looking for bare names. Use `self.price` to read
an attribute. [Annotation scopes](https://docs.python.org/3.15/reference/executionmodel.html#annotation-scopes)
have a special rule that lets them see an enclosing class namespace.

**CPython** can assign local variables numbered slots in a function
frame ahead of time. It doesn't need to search four dictionaries
for every local read.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Names, identity and mutability](./3-names-identity-and-mutability.md) · [Contents](./README.md#contents) · [5. Operators and expressions](./5-operators-and-expressions.md) →
