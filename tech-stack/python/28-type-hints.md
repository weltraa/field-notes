<a id="readme-top"></a>

## Type hints

A **type hint** describes which values a piece of code expects.
A static checker can compare a call with that description before
we run it. Python's [dynamic typing](./2-objects-and-data-types.md#dynamic-typing) still
determines what each operation does.

### Reading a signature

```python
def label(cups: int, *, note: str | None = None) -> str:
    if note is None:
        return str(cups)
    return f"{cups} ({note.strip()})"


print(label(2))  # => 2
print(label(2, note=" hot "))  # => 2 (hot)
```

| Hint | What it describes |
|---|---|
| `str \| None` | A string or `None`. A default makes an argument optional to supply. |
| `list[str]` | A list whose elements are strings |
| `tuple[str, int]`, `tuple[int, ...]` | A fixed pair or any number of integers |
| `dict[str, int]` | A dictionary mapping names to integers |
| `Literal["hot", "cold"]` from `typing` | One of two specific strings |
| `-> None` | A function that returns no useful value |
| `-> Never` from `typing` | A function that never returns normally |

After the early return the checker can **narrow** `note` to `str`.
Passing `note=3` would give a static error. Without a checker,
the call can enter the function and fail later at `strip`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a boundary

```python
def read_price(value: object) -> int:
    if isinstance(value, str):
        value = int(value)
    if isinstance(value, int) and not isinstance(value, bool):
        return value
    raise TypeError("Expected cents or a string of digits")


print(read_price("250"))  # => 250
```

`object` accepts any value but gives us only operations common to
all objects until we narrow it. `typing.Any` lets almost any use
through a static check. Keep it close to the untyped boundary.
`typing.cast(int, value)` returns the original object unchecked.
`int(value)` attempts an actual conversion.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Describing dictionary fields

```python
from typing import NotRequired, TypedDict


class Order(TypedDict, closed=True):
    item: str
    cups: int
    note: NotRequired[str]


order: Order = {"item": "tea", "cups": 2}
print(order.get("note", "regular"))  # => regular
print(type(order) is dict)  # => True
```

`NotRequired` permits a missing key. `str | None` as the value
type would allow a present key with value `None`. `closed=True`
tells a checker that extra keys are outside this shape. Use
`extra_items=int` instead for additional integer fields.
Validate [decoded data](./33-serialization.md) before treating it as an order.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading annotations at runtime

```python
from typing import get_type_hints


def ready(order: Order) -> bool:
    return order.paid


class Order:
    paid = True


print(ready(Order()))  # => True
print(get_type_hints(ready)["order"] is Order)  # => True
```

<details>
<summary><strong>Under the hood</strong> · Why can we refer to a class defined later?</summary>

Python normally evaluates these annotations lazily. By the time
`get_type_hints` asks for the types, `Order` exists. Looking up
an unresolved name too early can raise `NameError`. A name imported
only inside `if TYPE_CHECKING:` may be missing at runtime.

[`annotationlib`](https://docs.python.org/3.15/library/annotationlib.html)
supports values, forward references and string forms. Resolving
annotations can execute code. Inspect only trusted definitions.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [27. Dataclasses and enums](./27-dataclasses-and-enums.md) · [Contents](./README.md#contents) · [29. Generics](./29-generics.md) →
