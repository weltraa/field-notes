<a id="readme-top"></a>

## Serialization

**Serialization** turns a value into a representation we can
store or send. Choose the format by asking what the reader needs
to reconstruct.

### Choosing a format

| Format | Use it for | Watch for |
|---|---|---|
| JSON | Records exchanged with other languages | Keys are strings. Agree on dates, units and allowed numbers. |
| CSV | Rows in a spreadsheet or export | Quoting, delimiters and missing values need a convention. |
| TOML | Human-edited configuration | `tomllib` reads TOML. It has no writer. |
| `struct` | [Binary fields](./9-binary-data.md#reading-a-binary-field) with a known layout | Byte order, ranges and field lengths |
| `pickle` | Trusted Python-specific data that needs object reconstruction | Loading can execute arbitrary code. Never unpickle data from an untrusted source. |

Use [SQLite](./31-standard-library.md#querying-records) when we need to query and update
individual records instead of rewriting an entire document.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Encoding a record

```python
import json

order = {"item": "té", "cups": 2}
text = json.dumps(order, ensure_ascii=False, allow_nan=False)
print(text)  # => {"item": "té", "cups": 2}
data = json.loads(text)
print(data["cups"] * 250)  # => 500
```

`dumps` returns a string. `loads` reads a document from a string
or encoded bytes. Use `dump(obj, stream)` and `load(stream)`
with a text file. Repeated calls to `dump` don't form one valid
JSON document. For a stream of records, agree on one compact
JSON value per line and parse each line separately.

<details>
<summary><strong>Under the hood</strong> · What survives a round trip?</summary>

```python
import json

original = {42: ("tea", 2)}
restored = json.loads(json.dumps(original))
print(restored)  # => {'42': ['tea', 2]}
print(original == restored)  # => False
```

A tuple becomes a JSON array and comes back as a list. The key
became a string. Two references to the same nested list become
two independent arrays. `loads` builds the whole object tree in
memory. Bound the input size before parsing untrusted documents.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking decoded data

```python
import json


def read_order(text: str) -> tuple[str, int]:
    match json.loads(text):
        case {"item": str(name), "cups": int(n)} if type(n) is int and n > 0:
            return name, n
        case _:
            raise ValueError("Expected an item and a positive cup count")


print(read_order('{"item":"tea","cups":2}'))  # => ('tea', 2)
```

Invalid JSON raises `json.JSONDecodeError`. Valid JSON can still
describe an invalid order. The guard excludes booleans and zero.
Extra fields are accepted here, which lets the producer add fields.
Decide how to handle missing fields and incompatible format changes
before storing long-lived records. A [type hint](./28-type-hints.md) alone won't
check the document.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading rows and settings

```python
import csv
from io import StringIO

with StringIO('item,cups\n"tea, iced",2\n', newline="") as source:
    for row in csv.DictReader(source):
        print(row["item"], int(row["cups"]))  # => tea, iced 2
```

Open real CSV files with `newline=""` and the agreed encoding.
Let `csv` handle quoted commas and embedded newlines. The default
reader gives us strings for ordinary fields. Use `DictWriter`
with explicit `fieldnames` and `writeheader()` for an export.

```python
import tomllib

settings = tomllib.loads("[shop]\nprice = 250")
print(settings["shop"]["price"] * 2)  # => 500
```

`tomllib.loads` accepts text. For a file, open it in binary mode
and use `tomllib.load` so the parser can handle the encoding.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [32. Files and streams](./32-files-and-streams.md) · [Contents](./README.md#contents) · [34. Async and await](./34-async-and-await.md) →
