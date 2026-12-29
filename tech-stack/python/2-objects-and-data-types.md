<a id="readme-top"></a>

## Objects and data types

A number, a string and even a function are all **objects**. Each
object has an identity, a type and a value. The type determines
which operations we can use on it.

### Values and literals

A **literal** is a value we write directly in the source. Here
are a few literals and expressions we'll use throughout the guide.

| Expression | Type | Can we change the object? |
|---|---|---|
| `None` | `NoneType` | No. It represents the absence of a value. |
| `True`, `False` | `bool` | No |
| `250`, `2.5`, `2 + 3j` | `int`, `float`, `complex` | No |
| `"tea"`, `b"tea"` | `str`, `bytes` | No |
| `bytearray(b"tea")` | `bytearray` | Yes |
| `[2, 3]`, `(2, 3)` | `list`, `tuple` | Lists only |
| `{"tea": 250}`, `frozendict(tea=250)` | `dict`, `frozendict` | Dictionaries of type `dict` |
| `{"tea", "milk"}`, `frozenset("tea")` | `set`, `frozenset` | Sets of type `set` |

`{}` creates an empty dictionary. Use `set()` for an empty set.
An immutable container can still [refer to mutable objects](./3-names-identity-and-mutability.md#shallow-and-deep-copies).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Dynamic typing

```python
quantity = "3"
print(type(quantity).__name__)  # => str
print(quantity * 2)  # => 33

quantity = int(quantity)
print(type(quantity).__name__)  # => int
print(quantity * 2)  # => 6
```

The name `quantity` can refer to objects of different types.
Python decides what `*` means using the objects it has at runtime.
It can repeat text or multiply numbers. Adding `"3" + 2` raises
`TypeError`. Convert the text explicitly at the point where it
enters the program.

<details>
<summary><strong>Under the hood</strong> · Is a type also an object?</summary>

```python
price = 250
paid = True
print(type(price) is int)  # => True
print(type(int) is type)  # => True
print(isinstance(paid, int))  # => True
print(type(paid) is bool)  # => True
```

`int` is a class we can call. Its own type is `type`. The class
`bool` inherits from `int`, so `isinstance` accepts a boolean as
an integer. Use `type(value) is int` only when we really want to
exclude every subclass.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Duck typing

Suppose we just need the number of items in an order.

```python
def has_room(items):
    return len(items) < 3


print(has_room(["tea", "milk"]))  # => True
print(has_room(("tea", "milk", "ice")))  # => False
```

The function needs a length. Any object that supplies one can
take part. This is **duck typing**. A generator can supply items
one at a time yet have no length. Asking for `len` would rule it
out. See [protocols](./30-abstract-base-classes-and-protocols.md) for ways to describe these requirements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Names, identity and mutability](./3-names-identity-and-mutability.md) →
