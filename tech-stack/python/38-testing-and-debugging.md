<a id="readme-top"></a>

## Testing and debugging

Start with behavior a caller can observe. A price calculation is
easy to test if we can pass in numbers and get a result without
opening a terminal, database or network connection.

### Testing a contract

Save this example as `test_prices.py`.

```python
import unittest


def subtotal(price, cups):
    if cups < 0:
        raise ValueError("Negative quantity")
    return price * cups


class PriceTests(unittest.TestCase):
    def test_subtotal(self):
        for cups, expected in [(0, 0), (1, 250), (3, 750)]:
            with self.subTest(cups=cups):
                self.assertEqual(subtotal(250, cups), expected)

    def test_negative_quantity(self):
        with self.assertRaises(ValueError):
            subtotal(250, -1)


if __name__ == "__main__":
    suite = unittest.defaultTestLoader.loadTestsFromTestCase(PriceTests)
    result = suite.run(unittest.TestResult())
    print(result.testsRun, result.wasSuccessful())  # => 2 True
```

`subTest` tells us which quantity failed without creating a new
test method. The last block prints a small summary for this
example. For the full report and a failing exit status on errors,
use the test runner.

| Command | Selection |
|---|---|
| `python -m unittest -v test_prices` | Run this module with test names. |
| `python -m unittest test_prices.PriceTests.test_subtotal` | Run one method. |
| `python -m unittest discover -s . -p "test_*.py"` | Discover tests under the current directory. |

Use `assertEqual` for values, `assertIs` for identity and
`assertRaises` for a promised failure. Include a boundary, an
ordinary input and a failure the caller can recover from.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Isolating a dependency

```python
from unittest.mock import Mock


def checkout(prices, send):
    total = sum(prices)
    send(total)
    return total


notify = Mock()
print(checkout([250, 50], notify))  # => 300
notify.assert_called_once_with(300)
print(notify.call_count)  # => 1
```

Passing a callable lets us check a notification without sending
one. For a real interface, `create_autospec` can also check
argument names and counts. Prefer a real list or `StringIO` over
mocking every method of a container or file.

<details>
<summary><strong>Under the hood</strong> · Why didn't a patch change the result?</summary>

Suppose `shop.py` executes `from mailer import send`. The
[import](./20-modules-and-packages.md#import-forms) binds `shop.send` to the current
function object. Patching `mailer.send` later leaves that binding
alone. Use `patch("shop.send", autospec=True)` in a `with` block
to replace the name the code under test actually reads. Leaving
the block restores it.

</details>

Use `setUp` for fresh state before each test method and
`addCleanup` to register cleanup as each resource is acquired.
Cleanup functions still run if a later part of setup fails. Use
`unittest.IsolatedAsyncioTestCase` for [async tests](./34-async-and-await.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a docstring

```python
import doctest


def cups_in_boxes(boxes):
    """Return the number of cups in full boxes.

    >>> cups_in_boxes(3)
    18
    """
    return boxes * 6


if __name__ == "__main__":
    report = doctest.testmod()
    print(report.attempted, report.failed)  # => 1 0
```

`doctest` compares the displayed result to the text in the
docstring. It's useful for small public examples with predictable
output. Avoid raw set displays, changing timestamps and addresses.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Following a failure

1. Read the exception type and message at the end of the traceback.
   Find the last frame in our code. For a chained failure, inspect
   the original [cause](./18-exceptions.md#raising-and-chaining) too.
2. Reduce the failure to a small test. Start
   `python -m pdb test_prices.py` or put `breakpoint()` before
   the failing expression.
3. Use `where` for the stack, `p cups` to inspect a value, `n` for
   the next line, `s` to step into a call and `c` to continue.
4. Remove the temporary breakpoint. Keep the failing case as a
   regression test and run the whole suite after the fix.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [37. Runtime and memory](./37-runtime-and-memory.md) · [Contents](./README.md#contents) · [39. Profiling and benchmarking](./39-profiling-and-benchmarking.md) →
