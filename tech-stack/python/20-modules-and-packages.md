<a id="readme-top"></a>

## Modules and packages

A **module** groups definitions in a namespace. A Python file
named `receipt.py` can be imported as `receipt`. A **package**
is a module that can contain submodules.

### Import forms

```python
import math
import math as numbers
from math import ceil

print(math is numbers)  # => True
print(ceil(2.1), math.floor(2.1))  # => 3 2
```

| Statement | Which name can we use here? |
|---|---|
| `import collections.abc` | `collections`, then `collections.abc.Iterable` |
| `import collections.abc as abc` | `abc`, then `abc.Iterable` |
| `from collections.abc import Iterable` | `Iterable` directly |

A `from` import binds the current object to a local name.
Reassigning the attribute on the original module later leaves
that binding alone. This matters when [patching a test](./38-testing-and-debugging.md).
Avoid wildcard imports. They hide where names come from.

<details>
<summary><strong>Under the hood</strong> · When does the file run?</summary>

For an ordinary import, Python checks `sys.modules` by module name.
On a miss, finders locate a module specification. A loader helps
create the module and execute it. Python puts the module in the
cache before executing its body. A circular import can therefore
see a partially initialized module. Move shared definitions into
a third module if both sides need them at startup.

**CPython** can cache compiled code of imported modules in
`__pycache__`. A valid `.pyc` saves compilation in a later process.
The module's top-level statements still run on that process's first
ordinary import.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Running a package

Put a copy of [`receipt.py`](./1-program-structure.md#a-first-program) in a directory
named `shop`. Add an empty `__init__.py` and a `__main__.py`.

```text
shop/
    __init__.py
    __main__.py
    receipt.py
```

`shop/__main__.py`

```python
from .receipt import subtotal

print(subtotal(250, 3))  # => 750
```

Run `python -m shop` from the directory containing `shop`.
The leading dot starts at the current package. Running
`python shop/__main__.py` directly loses that package context.

- `import shop` executes `__init__.py` on first import. Keep
  this file small and expose the [public names](./40-pythonic-apis.md) there.
- `python -m shop` executes `shop.__main__` as the entry point.
- A namespace package can span directories without `__init__.py`.
  Start with a regular package for a single project.

If `import json` picks up our own `json.py`, rename the local
file. Inspect `module.__file__` for a file-backed module and
`sys.path` for the import search path.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loading on demand

```python
lazy import statistics


def middle(prices):
    return statistics.median(prices)


print(middle([250, 50, 80]))  # => 80
```

Under the default [lazy import policy](https://peps.python.org/pep-0810/),
the name initially refers to a proxy. First use resolves it.
This can save startup work for rarely used commands. It also
moves import failures and side effects to that first use. Keep
imports eager for required startup checks. Use `lazy import` at
module level outside `try`, functions and classes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [19. Context managers](./19-context-managers.md) · [Contents](./README.md#contents) · [21. Virtual environments and tools](./21-virtual-environments-and-tools.md) →
