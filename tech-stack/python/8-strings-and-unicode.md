<a id="readme-top"></a>

## Strings and Unicode

A `str` holds text. Indexing it gives us another string one Unicode
code point long. For encoded data, see [bytes](./9-binary-data.md).

### Reading and building strings

```python
line = "  tea,250\n"
item, price = line.strip().split(",", maxsplit=1)
print(item[0], item[-1], item[:2])  # => t a te
print(" / ".join([item.title(), price]))  # => Tea / 250
print(repr(line))  # => '  tea,250\n'
```

| Call | What do we get? |
|---|---|
| `s.strip()` | Text without surrounding whitespace |
| `s.removeprefix("ID-")` | Text with one exact leading `"ID-"` removed if present |
| `s.partition("=")` | A triple of the part before, the separator and the part after. The last two are empty if missing. |
| `s.split()` | Words separated by runs of whitespace |
| `s.split(",")` | Fields including empty ones. Use [`csv`](./33-serialization.md) for quoted fields. |
| `s.find("x")` | The first index or `-1`. `s.index("x")` raises `ValueError` on a miss. |
| `s.replace("tea", "coffee")` | Text with all occurrences replaced |

Strings are immutable. Keep the result of `strip`. Passing
`"ID-"` to `lstrip` would remove any run of those individual
characters. For a yes or no answer, use `"x" in s`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Formatting a value

```python
item = "tea"
price = 2.5
print(f"{item:<5}|{price:06.2f}")  # => tea  |002.50
print(f"{item!r} {price=}")  # => 'tea' price=2.5
print(f"{0.125:.1%}")  # => 12.5%
```

`<5` left-aligns in a field at least five characters wide.
`06.2f` pads with zeroes and displays two decimal places. `!r`
uses `repr`, which helps us see quotes and escapes. Formatting
doesn't change the number. A [t-string](https://docs.python.org/3.15/library/string.templatelib.html)
such as `t"Order {item}"` preserves the literal parts and evaluated
values in a `Template` for a processor to handle separately.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting characters

```python
from unicodedata import iter_graphemes, normalize

name = "cafe\u0301"
print(name == "café")  # => False
print(normalize("NFC", name) == "café")  # => True
print(len(name), len(name.encode("utf-8")))  # => 5 6
print(sum(1 for _ in iter_graphemes(name)))  # => 4
print("Straße".casefold() == "STRASSE".casefold())  # => True
```

The accent and the `e` take two code points and form one
**grapheme cluster**. Slicing by index can separate them. Use
`iter_graphemes` for boundaries, NFC for canonical equivalence and
`casefold` for caseless matching. Decide which distinctions matter
before turning user input into dictionary keys.

<details>
<summary><strong>Under the hood</strong> · Why join the pieces at the end?</summary>

**CPython** stores ordinary string data with one, two or four bytes
per code point depending on the largest code point needed. Its
internal storage can have a different size from the UTF-8 encoding.
Most proper substrings copy data. Repeatedly copying a growing
prefix can take quadratic time. `str.join` can determine the size
and width of the final string before filling it. Joining an iterator
may also keep all its pieces alive. Write chunks to a [stream](./32-files-and-streams.md)
to avoid holding the whole output.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Regular expressions

```python
import re

ticket = re.fullmatch(r"(?P<item>[a-z]+)-(?P<number>[0-9]+)", "tea-42")
if ticket:
    print(ticket["item"], int(ticket["number"]))  # => tea 42
print(re.findall(r"\d+", "A12 B3"))  # => ['12', '3']
```

Use a raw string so backslashes reach the pattern. `search` finds
a match anywhere, `match` starts at the beginning and `fullmatch`
requires the entire input. `\d` includes Unicode decimal digits.
Use `[0-9]` for an ASCII field. For a fixed prefix, `startswith`
usually says exactly what we need.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Numbers and arithmetic](./7-numbers-and-arithmetic.md) · [Contents](./README.md#contents) · [9. Binary data](./9-binary-data.md) →
