<a id="readme-top"></a>

## Context managers

A **context manager** tells Python how to enter and leave a block.
Use one when acquiring a resource creates an obligation to release
it, even if a later step fails.

### Entering and leaving a block

```python
from io import StringIO

with StringIO("tea\nmilk\n") as source:
    print(source.readline().strip())  # => tea

print(source.closed)  # => True
```

The name `source` is still in scope. The stream is closed, so
another read would raise `ValueError`. A `return`, `break` or
exception would also leave the block and run cleanup.

<details>
<summary><strong>Under the hood</strong> · Which method handles an exception?</summary>

1. Python obtains `__enter__` and `__exit__` through the manager's
   type. `__enter__` supplies the value assigned after `as`.
2. Once entry succeeds, Python arranges to call `__exit__` even if
   assigning that value fails. If entry itself fails, the manager
   must unwind any partial work.
3. A normal exit passes three `None` values. On an exception,
   `__exit__` receives its type, value and traceback. A true result
   suppresses that exception. A false result propagates it.

A `finally` block also runs on the way out. Avoid returning from
`finally` because that can discard an exception or replace an
earlier return value.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing a context manager

```python
from contextlib import contextmanager


@contextmanager
def extra_item(order, item):
    order.append(item)
    try:
        yield order
    finally:
        order.pop()


order = ["tea"]
with extra_item(order, "milk") as preview:
    print(preview)  # => ['tea', 'milk']
print(order)  # => ['tea']
```

The generator must yield exactly once. Setup runs before `yield`.
An exception in the body is raised back at the suspension point.
If we catch it just to log it, re-raise it to let the caller know.

This preview assumes the body leaves the last item in place.
For an editable preview, pass a fresh list instead. That costs
a [shallow copy](./3-names-identity-and-mutability.md#shallow-and-deep-copies) and keeps the original
independent of changes to the outer list.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Managing several resources

```python
from contextlib import ExitStack
from io import StringIO

with ExitStack() as stack:
    sources = [stack.enter_context(StringIO(s)) for s in ("2", "3")]
    print(sum(int(source.read()) for source in sources))  # => 5

print(all(source.closed for source in sources))  # => True
```

Use `with a, b` for a fixed pair. `ExitStack` records cleanup
actions as resources arrive and unwinds them in reverse order,
including when a later entry fails.

| Tool from `contextlib` | Use it for |
|---|---|
| `closing(obj)` | Call `close()` on an object such as a generator at block exit. |
| `suppress(FileNotFoundError)` | Ignore one expected failure in a small block. |
| `nullcontext(stream)` | Borrow a stream that the caller will close. |
| `aclosing(obj)`, `AsyncExitStack` | Await cleanup inside [`async with`](./34-async-and-await.md). |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [18. Exceptions](./18-exceptions.md) · [Contents](./README.md#contents) · [20. Modules and packages](./20-modules-and-packages.md) →
