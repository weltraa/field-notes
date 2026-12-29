<a id="readme-top"></a>

## Classes and instances

A **class** defines a type. Calling the class usually gives us a
new **instance**. Each order below has its own items and shares
the same methods with every other order.

### Creating an instance

```python
class Order:
    """Keep the items on one ticket."""

    def __init__(self, number):
        self.number = number
        self.items = []

    def add(self, item):
        """Append one item to this order."""
        self.items.append(item)


first = Order(41)
second = Order(42)
first.add("tea")
print(first.number, first.items)  # => 41 ['tea']
print(second.number, second.items)  # => 42 []
```

`self` is the instance receiving the call. We write it explicitly
as the first parameter. `first.add("tea")` supplies `first` for
us. For this method, `Order.add(first, "tea")` has the same effect.

<details>
<summary><strong>Under the hood</strong> · Who creates the instance?</summary>

For an ordinary class, calling `Order(41)` goes through
`type.__call__`. `__new__` creates the instance. If it returns an
instance of the requested class, initialization follows. `__init__`
sets up the object and must return `None`. Override `__new__` when
the value has to be set during creation, as for a subclass of an
immutable type. See [metaclasses](./26-class-creation-and-metaclasses.md) for calls on classes.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Class and instance attributes

```python
class Cup:
    size = "small"


tea = Cup()
milk = Cup()
tea.size = "large"
Cup.size = "medium"
print(tea.size, milk.size)  # => large medium
del tea.size
print(tea.size)  # => medium
```

`tea.size` hides the class attribute until we delete the instance
attribute. `milk` uses the class value throughout. Putting
`items = []` in the body of `Order` would let instances append
to a single shared list. Create mutable per-order state in
`__init__`. [Descriptors](./25-attribute-lookup-and-descriptors.md) can change how assignments work.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a method

```python
class Price:
    def __init__(self, cents):
        self.cents = cents

    @classmethod
    def from_text(cls, text):
        return cls(int(text))

    @staticmethod
    def is_valid(cents):
        return cents >= 0


price = Price.from_text("250")
print(price.cents, Price.is_valid(price.cents))  # => 250 True
```

| Definition | First argument supplied automatically | A good use |
|---|---|---|
| Ordinary method called on an instance | `self` | Read or edit one order. |
| `@classmethod` | `cls`, the receiving class | Build an instance of that class, including a subclass. |
| `@staticmethod` | None | Group a related calculation that needs neither class nor instance. |

A module-level function often suffices for an independent calculation.
A leading underscore such as `_items` marks an implementation
detail by convention. A name like `__items` triggers name mangling
to reduce accidental clashes with subclasses. Neither provides
access control.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [21. Virtual environments and tools](./21-virtual-environments-and-tools.md) · [Contents](./README.md#contents) · [23. Inheritance and composition](./23-inheritance-and-composition.md) →
