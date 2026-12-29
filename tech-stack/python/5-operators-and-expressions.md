<a id="readme-top"></a>

## Operators and expressions

An **expression** produces a value. In `total = price * cups`,
`price * cups` is the expression. The assignment binds `total`
to the result.

### Common operators

| Operation | Example | Result |
|---|---|---|
| Add, subtract, multiply, raise to a power | `2 + 3 * 2**2` | `14` |
| Divide, floor, take a remainder | `7 / 2`, `7 // 2`, `7 % 2` | `3.5`, `3`, `1` |
| Compare values | `3 != 4`, `3 <= 4` | `True`, `True` |
| Test membership | `"tea" in {"tea": 250}` | `True`. A dictionary tests its keys. |
| Test [identity](./3-names-identity-and-mutability.md#identity-and-equality) | `price is not None` | `True` when `price` is `0` |
| Combine sequences | `"a" + "b"`, `"ab" * 2` | `"ab"`, `"abab"` |
| Combine bits | `6 & 3`, `6 \| 3`, `6 ^ 3` | `2`, `7`, `5` |
| Shift or invert bits | `3 << 1`, `3 >> 1`, `~3` | `6`, `1`, `-4` |

Use `**` for powers. `^` is bitwise exclusive OR. For a fixed
width of eight bits, `(~3) & 0xff` gives `252`. Python's integers
can grow beyond a machine word.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Truthiness and defaults

`False`, `None`, numeric zero and empty built-in containers count
as false in a condition. A nonempty string such as `"False"` is
true. Objects can customize this test with [special methods](./24-special-methods.md).

```python
discount = 0
print(discount or 10)  # => 10
print(10 if discount is None else discount)  # => 0

stock = []
print(bool(stock))  # => False
print(stock and stock[0])  # => []
print(not stock)  # => True
```

`and` stops at the first false value. `or` stops at the first true
one. If neither stops early we get the last operand. Only `not`
always produces a boolean. Here short-circuiting saves us from
reading an item that doesn't exist.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Precedence and evaluation order

| From tighter to looser binding | Operators |
|---|---|
| Calls, indexing and attributes | `f()`, `a[i]`, `a.x` |
| Power and unary arithmetic | `**`, then unary `+`, `-`, `~` |
| Multiplication, then addition | `* / // % @`, then `+ -` |
| Shifts, then bit operations | `<< >>`, then `&`, then `^`, then `\|` |
| Comparisons | `< <= > >= == != in not in is is not` |
| Boolean operations | `not`, then `and`, then `or` |
| Conditional, lambda and assignment expressions | `x if test else y`, `lambda`, `:=` |

Powers group from the right. `-2**2` gives `-4`, while `2**-2`
gives `0.25`. Use parentheses when a reader might have to look
up the [precedence table](https://docs.python.org/3.15/reference/expressions.html#operator-precedence).

<details>
<summary><strong>Under the hood</strong> · How many times do we read the quantity?</summary>

```python
fields = ["3"]
if 1 <= (cups := int(fields.pop())) <= 5:
    print(cups)  # => 3
print(fields)  # => []
```

The assignment expression `:=` saves the number and yields it.
The chained comparison evaluates the middle operand once. If the
first comparison fails, Python skips the second. A separate
`cups = ...` line is also a good choice when the test gets longer.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Variables and scope](./4-variables-and-scope.md) · [Contents](./README.md#contents) · [6. Control flow and pattern matching](./6-control-flow-and-pattern-matching.md) →
