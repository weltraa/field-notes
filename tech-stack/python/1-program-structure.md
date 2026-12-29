<a id="readme-top"></a>

## Program structure

A Python program can fit in a single file. Save this one as
`receipt.py` and run it with `python receipt.py`.

### A first program

```python
"""Print a sample receipt when run as a script."""


def subtotal(price, quantity):
    """Return the cost of an order in cents."""
    return price * quantity


if __name__ == "__main__":
    cents = subtotal(250, 3)
    print(f"Total in cents is {cents}")  # => Total in cents is 750
```

Python executes the statements in order. `def` creates a function
and gives it the name `subtotal`. Its body runs when we call
`subtotal(250, 3)`. The `return` statement sends `750` back to
the caller. `print` writes a line to the terminal.

**Why the `if`?** Python sets `__name__` to `"__main__"` in the
program we start. If another file runs `import receipt`, the name
is `"receipt"`. We can call `receipt.subtotal` without printing
a sample receipt. See [imports](./20-modules-and-packages.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading Python code

- A colon introduces the body of a function or a branch. Indent
  each level by **four spaces**. Moving back out ends the block.
- A newline usually ends a statement. Inside `()`, `[]` or `{}` we
  can continue on another line. Break long calls inside the parentheses.
- `#` starts a comment outside a string. A string literal used as
  the first statement of a module, class or function is a
  **docstring**. `help(subtotal)` uses it to describe the function.
- The `f` in the last line lets us insert the value of `cents`
  into a [string](./8-strings-and-unicode.md#formatting-a-value).

Use `snake_case` for functions and variables, `CapWords` for classes
and `UPPER_CASE` for constants. Python distinguishes `price` from
`Price`. Save source files as UTF-8.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Running a file

| Command | What does it do? |
|---|---|
| `python --version` | Check for `Python 3.15.3`. |
| `python` | Start the interactive interpreter, also called the REPL. |
| `python -c "print(250 * 3)"` | Print `750` from the shell. |
| `python -m py_compile receipt.py` | Check that the file compiles without running its statements. |
| `python -m receipt` | Find the module and run it as the main program. |

Try typing `250 * 3` at the `>>>` prompt. The REPL displays `750`.
In a file the same expression produces no output. If the program
fails, read the last line of the [traceback](./18-exceptions.md) first, then
find the call in our file that led to it.

<details>
<summary><strong>Under the hood</strong> · What happens before the first line runs?</summary>

**CPython** parses the source into a tree, checks the scopes of
names and compiles the code to instructions called **bytecode**.
A syntax error near the bottom of this file can keep even the first
statement from running. A misspelled name inside `subtotal` might
only show up when we call it. We can [inspect the instructions](./37-runtime-and-memory.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Objects and data types](./2-objects-and-data-types.md) →
