<a id="readme-top"></a>

## Exceptions

An **exception** interrupts the current operation. Python looks
for a handler in the current block and then up the chain of calls.
If none handles it, we normally see a traceback.

### Catching an exception

```python
def read_cups(text):
    try:
        cups = int(text)
    except ValueError:
        return "Enter a whole number"
    else:
        return f"{cups} cups"


print(read_cups("3"))  # => 3 cups
print(read_cups("three"))  # => Enter a whole number
```

Keep the `try` block small. An exception raised in `else` won't
be mistaken for a conversion error. Python picks the first
matching `except`, including subclasses. Put specific cases first.

| Exception | Where to look first |
|---|---|
| `TypeError` | An unsupported operation or a call with the wrong arguments |
| `ValueError` | A supported type with an unsuitable value |
| `KeyError`, `IndexError` | Missing key or position. Both inherit from `LookupError`. |
| `AttributeError` | A failed attribute lookup |
| `FileNotFoundError`, `PermissionError` | Path or access problem. Both inherit from `OSError`. |
| `AssertionError` | A failed internal assumption |

`except Exception as error` handles most application errors.
A bare `except` also catches `KeyboardInterrupt` and `SystemExit`.
Catch only failures we can handle. Use `finally` or [`with`](./19-context-managers.md)
for cleanup on either path.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Raising and chaining

```python
class InvalidOrder(ValueError):
    """Signal an order the shop cannot accept."""


def quantity(text):
    try:
        cups = int(text)
    except ValueError as error:
        raise InvalidOrder("Expected digits") from error
    if cups < 1:
        raise InvalidOrder("Expected at least one cup")
    return cups


try:
    quantity("two")
except InvalidOrder as error:
    print(error)  # => Expected digits
    print(type(error.__cause__).__name__)  # => ValueError
```

`raise ... from error` translates the failure and keeps its cause.
Inside a handler, use bare `raise` to propagate the current exception.
`add_note` can attach context to a traceback without changing its type.

**Why avoid `assert cups > 0` here?** Optimized execution with
`python -O` can omit assertions. Validate external input with
ordinary checks that always run.

<details>
<summary><strong>Under the hood</strong> · What does a traceback keep alive?</summary>

A traceback links the frames involved in the failure. Saving an
exception can keep local objects from those frames reachable,
including a large input buffer. Python clears the name bound by
`except ... as error` when the handler ends to help break cycles.
For a long-lived report, store a formatted summary or use
`traceback.TracebackException.from_exception`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Several failures at once

```python
try:
    raise ExceptionGroup("orders", [ValueError("cups"), KeyError("tea")])
except* ValueError as invalid:
    print(len(invalid.exceptions))  # => 1
except* KeyError as missing:
    print(missing.exceptions[0].args[0])  # => tea
```

Each `except*` handles the matching part of the remaining group.
Both handlers can run. Unhandled exceptions continue outward.
`len(group.exceptions)` counts direct children, which can themselves
be groups. Use separate `try` statements for `except` and `except*`.
[Task groups](./34-async-and-await.md) can produce grouped failures.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [17. Functional programming and itertools](./17-functional-programming-and-itertools.md) · [Contents](./README.md#contents) · [19. Context managers](./19-context-managers.md) →
