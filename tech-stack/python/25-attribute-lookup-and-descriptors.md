<a id="readme-top"></a>

## Attribute lookup and descriptors

When we read `order.total`, the value can come from the instance,
a calculation or an inherited attribute. A **descriptor** is an
object on a class that participates in attribute access.

### Looking up an instance attribute

For `obj.name` with the usual `object.__getattribute__` behavior,
find the first definition of `name` on the class's [MRO](./23-inheritance-and-composition.md#method-resolution-order).
Then apply these rules in order.

| Priority | Where the value comes from |
|---|---|
| 1 | A data descriptor with `__get__` and a setter or deleter on its type |
| 2 | An entry named `name` in the instance dictionary, if present |
| 3 | A non-data descriptor's `__get__`, or the class attribute itself |
| 4 | If lookup raises `AttributeError`, normal dot access tries `__getattr__` if defined. |

`__getattribute__` runs for ordinary reads. `__getattr__` is a
fallback. Inside an override of `__getattribute__`, delegate with
`super().__getattribute__(name)`. Reading `self.name` there can
call the override again.

<details>
<summary><strong>Under the hood</strong> · Why does a function become a bound method?</summary>

```python
class Menu:
    def price(self):
        return 250


menu = Menu()
bound = menu.price
print(bound.__self__ is menu)  # => True
print(bound.__func__ is Menu.price)  # => True
print(bound())  # => 250
```

A function on a class is a non-data descriptor. Its `__get__`
binds the instance for a method call. Keeping `bound` also keeps
`menu` alive. **CPython** can avoid allocating a separate bound
method object for a direct call like `menu.price()`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping an attribute interface

```python
class Order:
    def __init__(self, cups):
        self.cups = cups

    @property
    def cups(self):
        return self._cups

    @cups.setter
    def cups(self, value):
        if value < 1:
            raise ValueError("Expected a positive count")
        self._cups = value


order = Order(2)
order.cups = 3
print(order.cups)  # => 3
```

A `property` is a data descriptor. Both initialization and later
assignments go through the setter. The separate `_cups` attribute
avoids recursion. Omitting the setter makes ordinary assignment
raise `AttributeError`. Use a method for work a caller should
expect to be slow, such as fetching a remote price.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Handling a missing attribute

```python
class Ticket:
    def __getattr__(self, name):
        if name == "currency":
            return "USD"
        raise AttributeError(name)


ticket = Ticket()
print(ticket.currency)  # => USD
ticket.currency = "MXN"
print(ticket.currency)  # => MXN
print(getattr(ticket, "note", "plain"))  # => plain
```

The first read reaches `__getattr__`. The second finds an instance
entry first. Raise `AttributeError` for genuinely missing names
so `getattr` with a default and `hasattr` can recognize them.
Returning `None` for every missing name can hide typing mistakes.

Both helpers can run a property getter. For an inspection tool,
`inspect.getattr_static` can retrieve a descriptor itself without
running that getter.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reusing a validation rule

```python
class Positive:
    def __set_name__(self, owner, name):
        self.storage = "_" + name

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return getattr(instance, self.storage)

    def __set__(self, instance, value):
        if value <= 0:
            raise ValueError("Expected a positive value")
        setattr(instance, self.storage, value)


class Box:
    width = Positive()
    height = Positive()


small = Box()
large = Box()
small.width, small.height = 2, 3
large.width = 10
print(small.width * small.height, large.width)  # => 6 10
print(isinstance(Box.width, Positive))  # => True
```

Class creation tells each descriptor its name with `__set_name__`.
The descriptor stores the **name** of a field. It stores the
**value** on the particular box. Keeping the width on the descriptor
itself would share one value across boxes. Access through `Box.width`
passes `None` as the instance.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Slots and instance storage

```python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x, y):
        self.x = x
        self.y = y


point = Point(2, 3)
print(point.x, hasattr(point, "__dict__"))  # => 2 False
```

`__slots__` creates class-level descriptors for named fields.
For many small instances, **CPython** can save space by reserving
fixed slots for references and omitting the usual instance dictionary.
Fields remain mutable. A base with a dictionary still supplies one.
A subclass without its own `__slots__` can bring it back. Include
`"__weakref__"` if the instances need [weak references](./37-runtime-and-memory.md) and
no base supplies support.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [24. Special methods](./24-special-methods.md) · [Contents](./README.md#contents) · [26. Class creation and metaclasses](./26-class-creation-and-metaclasses.md) →
