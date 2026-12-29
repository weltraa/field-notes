<a id="readme-top"></a>

## Class creation and metaclasses

A `class` statement runs code and produces a class object. The
**metaclass** is the type of that object. For an ordinary class,
the metaclass is `type`.

### Following a class definition

```python
events = []


def record(cls):
    events.append("decorator")
    return cls


class Field:
    def __set_name__(self, owner, name):
        events.append(name)


class Base:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        events.append("subclass")


@record
class Order(Base):
    events.append("body")
    price = Field()


print(events)  # => ['body', 'price', 'subclass', 'decorator']
print(type(Order) is type)  # => True
```

<details>
<summary><strong>Under the hood</strong> · What happens between the class header and the final name?</summary>

1. Python resolves the bases, selects a compatible metaclass and
   prepares the namespace, using `__prepare__` when provided.
2. It executes the class body in that namespace. Method definitions
   create functions. Their bodies wait for a call.
3. The metaclass receives the class name, bases and namespace.
   During ordinary `type.__new__`, Python calls `__set_name__`
   on fields that define it and invokes the parent's
   `__init_subclass__` through the new class's MRO.
4. Python applies any class decorators and binds the name to the
   result. A decorator can even return a different class.

A descriptor attached later by assignment needs an explicit
`__set_name__` call if it relies on that hook.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Registering subclasses

```python
from typing import ClassVar


class Export:
    formats: ClassVar[dict[str, type[Export]]] = {}

    def __init_subclass__(cls, *, kind, **kwargs):
        super().__init_subclass__(**kwargs)
        if kind in cls.formats:
            raise ValueError(f"Duplicate format {kind}")
        cls.formats[kind] = cls


class Text(Export, kind="text"):
    def render(self, item):
        return item.upper()


exporter = Export.formats["text"]()
print(exporter.render("tea"))  # => TEA
```

The class header passes `kind` to the hook. Forward unused options
so other bases can participate. Registration runs when the class
definition executes. A plugin in an unimported module won't be
in the dictionary. A regular dictionary also keeps every registered
class alive.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Customizing the class itself

```python
class MenuType(type):
    def __len__(cls):
        return len(cls.items)


class Menu(metaclass=MenuType):
    items = ("tea", "milk")


print(type(Menu) is MenuType)  # => True
print(len(Menu))  # => 2
```

`len(Menu)` looks for `__len__` on `MenuType`. Defining it on
`Menu` would support `len(Menu())` instead. The metaclass must
be a subclass of the metaclasses required by all bases or class
creation fails with a metaclass conflict.

| If we need to change | Start with |
|---|---|
| One attribute | A [property or descriptor](./25-attribute-lookup-and-descriptors.md) |
| One class after creation | A decorator such as [`dataclass`](./27-dataclasses-and-enums.md) |
| Every new subclass | `__init_subclass__` |
| Namespace preparation or special operations on class objects | A metaclass |

In the example, `len(Menu.items)` already expresses the calculation.
Reserve a custom metaclass for cases that justify adding a rule
to every class that uses it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [25. Attribute lookup and descriptors](./25-attribute-lookup-and-descriptors.md) · [Contents](./README.md#contents) · [27. Dataclasses and enums](./27-dataclasses-and-enums.md) →
