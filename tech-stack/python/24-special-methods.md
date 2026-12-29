<a id="readme-top"></a>

## Special methods

Names with double underscores on both sides are often called
**dunder names**. Python uses special methods to connect the types
we define to operations such as `len(order)` and `a + b`.

### Representing a value

```python
class Ticket:
    def __init__(self, number):
        self.number = number

    def __repr__(self):
        return f"Ticket({self.number!r})"

    def __str__(self):
        return f"Order #{self.number}"


ticket = Ticket(42)
print(ticket)  # => Order #42
print([ticket])  # => [Ticket(42)]
```

`str` aims at the reader. `repr` helps us distinguish values
while debugging. Containers such as lists use their elements'
`repr`. Leave sensitive details out of both. If `__str__` is
absent, the default implementation uses `__repr__`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Supporting built-in operations

```python
class Menu:
    def __init__(self, *items):
        self._items = items

    def __len__(self):
        return len(self._items)

    def __getitem__(self, index):
        return self._items[index]


menu = Menu("tea", "milk", "ice")
print(len(menu), menu[-1], menu[:2])  # => 3 ice ('tea', 'milk')
print(bool(Menu()), "milk" in menu)  # => False True
```

| Expression | What Python looks for |
|---|---|
| `bool(x)` | `__bool__`, then `__len__`, otherwise true |
| `x[i:j]` | `__getitem__` with a `slice` object |
| `item in x` | `__contains__`, then iteration, then indexed traversal |
| `x(value)` | `__call__` on the type |
| `format(x, spec)` | `__format__` with the format specification |

<details>
<summary><strong>Under the hood</strong> · Why can't we give just one instance a new length?</summary>

Implicit special method lookup generally starts on the object's
type and skips its instance dictionary. Assigning a function to
`menu.__len__` can change what `menu.__len__()` calls without
changing `len(menu)`. Define these methods on the class. The
[ordinary lookup order](./25-attribute-lookup-and-descriptors.md) applies to most explicit attribute reads.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Equality and hashing

```python
class Cart:
    def __init__(self, items):
        self.items = list(items)

    def __eq__(self, other):
        if not isinstance(other, Cart):
            return NotImplemented
        return self.items == other.items


cart = Cart(["tea"])
print(cart == Cart(["tea"]))  # => True
print(cart == ["tea"])  # => False
print(Cart.__hash__ is None)  # => True
```

Overriding equality without defining a hash normally makes a class
unhashable. This is useful here. Editing the items could change a
comparison while the cart was in a set. For a [frozen record](./27-dataclasses-and-enums.md)
with hashable fields, a generated hash can follow equality.
A custom hash must use stable data that agrees for equal values.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Cooperating with another type

```python
class Cups:
    def __init__(self, count):
        self.count = count

    def __mul__(self, factor):
        if not isinstance(factor, int):
            return NotImplemented
        return Cups(self.count * factor)

    __rmul__ = __mul__


print((3 * Cups(2)).count)  # => 6
```

If the left type can't multiply these values, returning
`NotImplemented` lets Python consider the reflected operation on
the right. A more specific right subclass can get priority.
Unsupported multiplication eventually raises `TypeError`.
Equality can fall back to identity. `NotImplementedError` is an
exception and has a different purpose.

For `x *= y`, Python first tries `__imul__`. If unavailable or
unsupported it falls back to multiplication, then assigns the
result. See [mutation and replacement](./3-names-identity-and-mutability.md#mutating-or-replacing-an-object).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [23. Inheritance and composition](./23-inheritance-and-composition.md) · [Contents](./README.md#contents) · [25. Attribute lookup and descriptors](./25-attribute-lookup-and-descriptors.md) →
