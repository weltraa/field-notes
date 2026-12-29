<a id="readme-top"></a>

## Standard library

Before adding a dependency, look for the operation in the
[standard library](https://docs.python.org/3.15/library/).
Many common tasks need only a built-in function or one import.

### Finding a module

| Task | Where to start |
|---|---|
| Visit pairs, stop early or add values | [`zip`, `enumerate`](./14-iterators-and-generators.md), `any`, `all`, `sum` |
| Count, group or prioritize items | [`collections`, `heapq`, `bisect`](./12-sorting-and-specialized-collections.md) |
| Work with numbers | [`math`, `decimal`, `fractions`](./7-numbers-and-arithmetic.md), `statistics` |
| Match text or handle Unicode | [`re`, `unicodedata`](./8-strings-and-unicode.md) |
| Combine functions or streams | [`functools`, `operator`, `itertools`](./17-functional-programming-and-itertools.md) |
| Work with paths and temporary files | [`pathlib`, `tempfile`, `io`](./32-files-and-streams.md), `shutil` |
| Read and exchange records | [`json`, `csv`, `tomllib`](./33-serialization.md), `sqlite3` |
| Run another program | `subprocess.run` with an argument list and `check=True` |
| Diagnose a problem | `logging`, [`traceback`, `pdb`, `unittest`](./38-testing-and-debugging.md) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Dates and elapsed time

```python
from datetime import UTC, datetime, timedelta

placed = datetime.fromisoformat("2026-01-02T09:30:00-06:00")
ready = placed + timedelta(minutes=15)
print(ready.astimezone(UTC).isoformat())  # => 2026-01-02T15:45:00+00:00
print((ready - placed).total_seconds())  # => 900.0
```

| Question | Tool |
|---|---|
| What day is it here? | `date.today()` |
| Which instant is it? | `datetime.now(UTC)` |
| How do we show it in a named region? | `instant.astimezone(ZoneInfo("America/Monterrey"))` with `zoneinfo` data installed |
| Has a deadline passed? | `time.monotonic()` |
| How long did a call take? | Subtract two readings of [`time.perf_counter()`](./39-profiling-and-benchmarking.md). |

An **aware** datetime includes enough time zone information to
identify an instant. A numeric offset alone doesn't describe future
clock changes. Use `ZoneInfo` for regional rules. Convert both
instants to UTC before measuring elapsed time across an offset
change. `timedelta.seconds` omits whole days. `total_seconds()`
includes them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Command-line programs

```python
from argparse import ArgumentParser

parser = ArgumentParser(description="Price an order in cents.")
parser.add_argument("cups", type=int)
parser.add_argument("--price", type=int, default=250)
args = parser.parse_args(["3", "--price", "200"])
print(args.cups * args.price)  # => 600
```

Passing a list makes the parser easy to test. Call `parse_args()`
to read arguments after the program name. The parser supplies
`--help` and reports an invalid integer before the calculation.
Check business rules such as a minimum of one cup separately.

For a command, reserve standard output for its result. Use
`logging.getLogger(__name__)` in each module. Configure handlers
and levels once at the entry point. A call such as
`logger.debug("Read %d orders", count)` can defer formatting until
a handler needs the message. Expensive arguments still run first.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Querying records

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as db:
    with db:
        db.execute("CREATE TABLE menu (item TEXT PRIMARY KEY, cents INT)")
        db.execute("INSERT INTO menu VALUES (?, ?)", ("tea", 250))
    row = db.execute("SELECT cents FROM menu WHERE item = ?", ("tea",))
    print(row.fetchone())  # => (250,)
```

Bind values with placeholders. `("tea",)` supplies a one-item
tuple. `fetchone()` returns `None` when there is no row. Iterate
over a cursor to avoid building a list of all matching rows.

<details>
<summary><strong>Under the hood</strong> · Why two context managers?</summary>

With this transaction setting, the inner connection context commits
successful work or rolls it back on failure. The connection stays
open for the query. The outer `closing` calls `db.close()` after
the query. The in-memory database lasts for this connection. Use
a path for a database that survives the program.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [30. Abstract base classes and protocols](./30-abstract-base-classes-and-protocols.md) · [Contents](./README.md#contents) · [32. Files and streams](./32-files-and-streams.md) →
