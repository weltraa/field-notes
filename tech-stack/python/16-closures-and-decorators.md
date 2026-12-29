<a id="readme-top"></a>

## Closures and decorators

We can pass functions to other functions and return them as results.
A **closure** keeps access to names in an enclosing function even
after that function returns.

### Keeping state

```python
def ticket_counter():
    number = 0

    def issue():
        nonlocal number
        number += 1
        return number

    return issue


front = ticket_counter()
pickup = ticket_counter()
print(front(), front(), pickup())  # => 1 2 1
```

Each call to `ticket_counter` creates a separate binding for `number`.
`nonlocal` lets `issue` rebind that variable. For several related
operations on the same state, a [class](./22-classes-and-instances.md) can make the state
easier to inspect and test.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Capturing a loop variable

```python
def make_labels():
    return [lambda: name for name in ("tea", "milk")]


def save_labels():
    return [lambda item=name: item for name in ("tea", "milk")]


print([label() for label in make_labels()])  # => ['milk', 'milk']
print([label() for label in save_labels()])  # => ['tea', 'milk']
```

A `lambda` creates a function from a single expression. In the
first list, both functions look up `name` when called. By then the
loop has finished. Ruff's optional `B023` check flags this exact
mistake. The second list uses a [default argument](./15-functions-and-arguments.md#default-values)
to save the current reference when each function is created.

<details>
<summary><strong>Under the hood</strong> · Where did the old local variable go?</summary>

**CPython** can store a captured binding in a **cell** shared by
the outer and inner functions. A function's `__closure__` holds
its cells. Updating one binding changes what every closure sharing
that cell sees. A closure that needs a single total can accidentally
retain an entire order history if it captures the list instead.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Wrapping a function

```python
from functools import wraps


def show_result(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        result = function(*args, **kwargs)
        print(function.__name__, result)
        return result

    return wrapper


@show_result
def subtotal(price, quantity=1):
    """Return the order cost in cents."""
    return price * quantity


total = subtotal(250, quantity=2)  # => subtotal 500
print(total, subtotal.__name__)  # => 500 subtotal
```

Writing `@show_result` above the definition has the effect of
`subtotal = show_result(subtotal)`. Decoration happens when the
definition runs. The wrapper runs on each call. Forgetting
`return result` would turn every successful result into `None`.

`wraps` copies metadata such as the name and docstring and adds
`__wrapped__` so tools can reach the original function. The
wrapper still costs an extra call. An async function needs a
wrapper that [awaits the result](./34-async-and-await.md) to observe its completion.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stacking decorators

```python
from functools import wraps


def surround(mark):
    def decorate(function):
        @wraps(function)
        def wrapped():
            return mark + function() + mark

        return wrapped

    return decorate


@surround("*")
@surround("-")
def heading():
    return "Tea"


print(heading())  # => *-Tea-*
```

`surround("*")` builds a decorator. Python evaluates the decorator
expressions from the top down and applies the resulting decorators
from the bottom up. The outer wrapper receives `"-Tea-"`. This
order also determines whether a logging wrapper sees every call or
only [cache misses](./17-functional-programming-and-itertools.md#remembering-a-result).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [15. Functions and arguments](./15-functions-and-arguments.md) · [Contents](./README.md#contents) · [17. Functional programming and itertools](./17-functional-programming-and-itertools.md) →
