<a id="readme-top"></a>

## Abstract base classes and protocols

Suppose several printers can issue a receipt. We can provide a
base class for authors of new printers, or describe the operation
we need from any existing printer.

### Abstract base classes

```python
from abc import ABC, abstractmethod


class Printer(ABC):
    @abstractmethod
    def write(self, text: str) -> None:
        """Write one piece of text."""

    def receipt(self, cents: int) -> None:
        self.write(f"Total {cents}")


class Console(Printer):
    def write(self, text: str) -> None:
        print(text)


Console().receipt(250)  # => Total 250
```

An **abstract base class** (ABC) can supply shared behavior and
require subclasses to implement missing parts. `Printer()` raises
`TypeError` while `write` is abstract. A concrete subclass inherits
`receipt` and supplies its own `write`.

An ABC checks for unresolved abstract methods at instantiation.
An override with an incompatible signature can still get through.
Use `@typing.override` and a checker to catch a misspelled override
or incompatible parameters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Structural typing

```python
from typing import Protocol


class Writer(Protocol):
    def write(self, text: str, /) -> int: ...


class Buffer:
    def __init__(self) -> None:
        self.parts: list[str] = []

    def write(self, value: str) -> int:
        self.parts.append(value)
        return len(value)


def send(output: Writer) -> int:
    return output.write("tea")


buffer = Buffer()
print(send(buffer), buffer.parts)  # => 3 ['tea']
```

A type checker can accept `Buffer` as a `Writer` without an
inheritance declaration. This is [**structural typing**](https://typing.python.org/en/latest/spec/protocol.html).
Only the operations in the protocol matter. The `/` lets the two
methods use different parameter names. A caller can pass a
positional argument but can't demand a keyword named `text`.

A writable attribute in a protocol promises both reads and writes.
Use a read-only `@property` for a value the caller only reads.
See [variance](./29-generics.md#a-generic-class).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Runtime checks

```python
from collections.abc import Mapping, Sequence

print(isinstance(frozendict(tea=250), Mapping))  # => True
print(isinstance("tea", Sequence))  # => True
print(isinstance(iter([1, 2]), Sequence))  # => False
```

| Need | Start with |
|---|---|
| One pass through items | `collections.abc.Iterable` for hints. Call `iter` to obtain an iterator. |
| Indexing and length | `Sequence`. Check separately if strings are unsuitable. |
| Read entries by key | `Mapping`. Use `MutableMapping` if we need to edit it. |
| Shared implementation and required overrides | An ABC with ordinary inheritance |
| Static checks across unrelated classes | A small `Protocol` |

<details>
<summary><strong>Under the hood</strong> · Does a runtime check verify the full interface?</summary>

By default a user-defined protocol can't be used with `isinstance`.
`@typing.runtime_checkable` enables a limited presence check for
members. It doesn't verify signatures or their behavior. Python
uses static attribute lookup here, so a dynamic `__getattr__`
can give a different answer from ordinary dot access.

An ABC can also register a virtual subclass. Registration affects
`isinstance` and `issubclass` without adding the ABC to the
[MRO](./23-inheritance-and-composition.md#method-resolution-order) or giving it any methods.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [29. Generics](./29-generics.md) · [Contents](./README.md#contents) · [31. Standard library](./31-standard-library.md) →
