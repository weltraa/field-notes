<a id="readme-top"></a>

## Generics

A **generic** expresses a relationship between types. When we
take the first item of a sequence, the result should have the
same type as its elements.

### Connecting inputs and results

```python
from collections.abc import Sequence


def first[T](items: Sequence[T]) -> T:
    """Return the first item or raise IndexError for an empty sequence."""
    return items[0]


print(first(["tea", "milk"]).upper())  # => TEA
print(first((250, 50)) + 10)  # => 260
```

The checker infers `T` from each call. Returning `object` would
lose the information that lets us call `upper` on the first result.
`Sequence` promises indexing. `Iterable` alone would also accept
a generator, for which `items[0]` needn't work.

| Declaration | Meaning |
|---|---|
| `def first[T](...) -> T` | A fresh type parameter for this function |
| `def keep[T: str](text: T) -> T` | A bound permits `str` and its subtypes. The function must preserve the chosen type. |
| `def join[T: (str, bytes)](a: T, b: T) -> T` | A constraint chooses one of two types for the call. |
| `type Pair[T] = tuple[T, T]` | A reusable alias. `Pair[int]` describes two integers. |
| `class Box[T = str]` | Use `str` as the default type argument when none is supplied or inferred. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A generic class

```python
from dataclasses import dataclass


@dataclass
class Box[T]:
    value: T


def unpack[T](box: Box[T]) -> T:
    return box.value


ticket = Box(42)
print(unpack(ticket) + 1)  # => 43
print(type(ticket) is Box)  # => True
```

**Why can't we pass `list[str]` as `list[object]`?** Someone
receiving the latter could append an integer. A mutable `list`
is **invariant** in its element type. A `Sequence[object]` allows
us to read objects without promising an append operation. Its
element type is **covariant**, so a `Sequence[str]` fits.

Checkers infer variance for classes declared with this syntax.
`Box` both exposes and accepts a value through a writable field.
A caller must respect that field's type.

<details>
<summary><strong>Under the hood</strong> · Does Python generate a new class for each item type?</summary>

`list[int]` carries type information for tools. `list[int]()`
still produces a list. The interpreter doesn't check every insert
or compile a specialized list class for each annotation.
`isinstance(values, list[int])` raises `TypeError`. Check `list`
first and validate the elements separately when needed.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Preserving a call signature

```python
from collections.abc import Callable
from functools import wraps


def twice[**P, R](function: Callable[P, R]) -> Callable[P, tuple[R, R]]:
    @wraps(function)
    def wrapped(*args: P.args, **kwargs: P.kwargs) -> tuple[R, R]:
        return function(*args, **kwargs), function(*args, **kwargs)

    return wrapped


@twice
def total(*, cups: int) -> int:
    return 250 * cups


print(total(cups=2))  # => (500, 500)
```

`P` represents the original parameter list, including keyword-only
arguments. `R` connects its result type to both elements of the
pair. A checker can still reject `total(2)`. `Callable[..., R]`
would give up that argument check. Use this sort of wrapper only
for operations we can safely repeat.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [28. Type hints](./28-type-hints.md) · [Contents](./README.md#contents) · [30. Abstract base classes and protocols](./30-abstract-base-classes-and-protocols.md) →
