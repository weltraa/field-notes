<a id="readme-top"></a>

## Control flow and pattern matching

Use `if` to choose a branch, a loop to repeat a step and `match`
when the shape of the input tells us what to do.

### Choosing a branch

```python
cups = 3
if cups < 1:
    label = "empty"
elif cups == 1:
    label = "single"
else:
    label = "group"

print(label)  # => group
print("cup" if cups == 1 else "cups")  # => cups
```

Python takes the first matching branch. Separate `if` statements
let several branches run. A conditional expression evaluates only
the chosen value. Use it for a short choice inside an expression.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loops and early exits

```python
for number, item in enumerate(["", "tea", "milk"], start=1):
    if not item:
        continue
    print(number, item)  # => 2 tea
    break
else:
    print("No order")
```

| Statement | When do we use it? |
|---|---|
| `for item in items` | Visit each item. Use `range(3)` to repeat a step three times. |
| `while condition` | Test a condition before each pass. Make sure the loop can finish. |
| `continue` | Skip the rest of this pass. |
| `break` | Leave the innermost loop. |
| `pass` | Do nothing where the syntax requires a statement. |
| `return value` | Leave the entire [function](./15-functions-and-arguments.md). |

**Which `if` owns the `else`?** Here it belongs to the loop.
It runs on normal exhaustion, even for an empty input. `break`
skips it. A `while` loop can also have an `else` that runs when
its condition becomes false.

```python
remaining = 13
boxes = 0
while remaining > 0:
    remaining -= 6
    boxes += 1

print(boxes)  # => 3
```

For a fixed box size, [integer arithmetic](./7-numbers-and-arithmetic.md) can give the same
answer in one step. A loop helps if the size varies with each box.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Pattern matching

```python
def describe(message):
    match message:
        case {"item": str(name), "cups": int(n)} if n > 0:
            return f"{n} of {name}"
        case ["cancel", number] | ["void", number]:
            return f"Cancel {number}"
        case _:
            return "Unknown order"


print(describe({"item": "tea", "cups": 2, "paid": True}))  # => 2 of tea
print(describe(("void", 42)))  # => Cancel 42
print(describe("tea"))  # => Unknown order
```

A **pattern** can test and unpack a value together. A **guard**
such as `if n > 0` runs after a successful match. The first case
whose pattern and guard succeed wins. `_` discards a value.

<details>
<summary><strong>Under the hood</strong> · Why does a tuple match a pattern written with brackets?</summary>

Sequence patterns accept matching sequence types, including lists
and tuples. Strings, `bytes` and `bytearray` are excluded. A mapping
pattern requires the named keys and accepts extra ones. A class
pattern such as `int(n)` checks `isinstance`. That includes `True`,
so use a stricter guard for [external data](./33-serialization.md).

A bare name captures a value. To compare against a constant, use
a literal or a qualified name such as `Status.PAID`. Both sides
of an OR pattern must bind the same names.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Operators and expressions](./5-operators-and-expressions.md) · [Contents](./README.md#contents) · [7. Numbers and arithmetic](./7-numbers-and-arithmetic.md) →
