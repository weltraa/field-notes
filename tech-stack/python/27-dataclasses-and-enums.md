<a id="readme-top"></a>

## Dataclasses and enums

A **dataclass** gives fields names and can generate the methods
we'd otherwise write for a record. An **enum** gives names to a
fixed set of choices, such as the states of an order.

### Defining a record

```python
from dataclasses import dataclass, field


@dataclass
class Order:
    number: int
    items: list[str] = field(default_factory=list)

    def __post_init__(self):
        if self.number < 1:
            raise ValueError("Expected a positive ticket number")


first = Order(41)
second = Order(42)
first.items.append("tea")
print(first)  # => Order(number=41, items=['tea'])
print(second.items)  # => []
print(second == Order(42))  # => True
```

`@dataclass` reads the field annotations. By default it generates
an initializer, a representation and equality between instances
of the same class. Annotations alone don't validate the arguments.
The generated initializer calls `__post_init__` after assigning
the fields.

| Option | What changes? |
|---|---|
| `field(default_factory=list)` | Each omitted value gets a new list. |
| `field(repr=False)` | Omit a field from the generated representation. |
| `field(compare=False)` | Leave a field out of generated comparisons. |
| `kw_only=True` | Require keywords for the fields. Useful for several similar values. |
| `order=True` | Generate ordering by the compared fields in definition order. |
| `slots=True` | Generate [slots](./25-attribute-lookup-and-descriptors.md#slots-and-instance-storage) and return a new class. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Updating a value

```python
from dataclasses import dataclass, replace


@dataclass(frozen=True, slots=True)
class Line:
    item: str
    cups: int = 1


single = Line("tea")
pair = replace(single, cups=2)
print(single.cups, pair.cups)  # => 1 2
print({single: 250}[Line("tea")])  # => 250
```

`frozen=True` blocks ordinary field assignment. With generated
equality it normally gives us a hash based on the fields. A frozen
instance containing a list can still have its list edited and can
fail to hash.

<details>
<summary><strong>Under the hood</strong> · Does converting a record copy everything?</summary>

`replace` builds an instance through the initializer. Unchanged
ordinary input fields are passed along by reference. Derived
`init=False` fields may be recomputed. `dataclasses.asdict` recurses
through records, dictionaries, lists and tuples and calls `deepcopy`
on other values. For a shallow mapping, iterate over `fields(obj)`
and read each field with `getattr(obj, field.name)`. Pick explicit
fields for a [public file format](./33-serialization.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Naming a set of choices

```python
from enum import Enum, unique


@unique
class Status(Enum):
    OPEN = "open"
    PAID = "paid"


state = Status("paid")
print(state is Status.PAID)  # => True
print(Status["OPEN"].value)  # => open
print([member.name for member in Status])  # => ['OPEN', 'PAID']
```

`Status(value)` raises `ValueError` for an unknown value.
`Status[name]` raises `KeyError` for an unknown name. `@unique`
rejects repeated values, which otherwise create aliases.

Use `Enum` to keep a choice distinct from its underlying value,
`StrEnum` or `IntEnum` for interoperability with existing string
or integer interfaces and `Flag` to combine independent options.
`auto()` can choose values for internal use. Give values explicit
names or codes when another program stores them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [26. Class creation and metaclasses](./26-class-creation-and-metaclasses.md) · [Contents](./README.md#contents) · [28. Type hints](./28-type-hints.md) →
