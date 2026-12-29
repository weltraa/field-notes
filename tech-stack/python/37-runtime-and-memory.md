<a id="readme-top"></a>

## Runtime and memory

Python lets us work with objects without freeing them ourselves.
An object stays alive while our program can still reach it. The
language leaves the timing of reclamation to the implementation.

### From source to bytecode

Running the [receipt](./1-program-structure.md) calls `subtotal` with two integers.
We can ask **CPython** how it compiled the multiplication.

```python
import dis


def subtotal(price, cups):
    return price * cups


ops = dis.get_instructions(subtotal)
print([op.argrepr for op in ops if op.opname == "BINARY_OP"])  # => ['*']
print(subtotal(250, 3))  # => 750
```

A function holds a **code object** with instructions and constants.
An active call has a **frame** with local bindings, a position in
the code and working space for evaluating expressions. The code
loads the inputs, multiplies and returns the result. Several calls
can use the same code with different frames.

<details>
<summary><strong>Under the hood</strong> · Can the instructions change while the program runs?</summary>

**CPython** can specialize frequently executed operations for
the types it sees and keep information near the instructions in
inline caches. A fast path for two integers needs checks so a
later call with other types still behaves correctly. Use
`dis.dis(subtotal, adaptive=True, show_caches=True)` after repeated
calls to inspect a particular build. Opcode names, optimizations
and the availability of a just-in-time compiler are implementation
details. Don't rely on an instruction count as a timing estimate.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Following references

```python
class Ticket:
    pass


current = Ticket()
history = [current]
alias = current
del current
print(history[0] is alias)  # => True
history.clear()
print(isinstance(alias, Ticket))  # => True
```

| Step | Which references keep the ticket alive in our code? |
|---|---|
| `current = Ticket()` | `current` |
| `history = [current]` | `current` and the list slot |
| `alias = current` | Both names and the slot |
| `del current` | `alias` and the slot |
| `history.clear()` | `alias` |

**CPython** uses reference counting. In a standard build, dropping
the last strong reference to an ordinary acyclic object usually
leads to immediate deallocation. Releasing one container can in
turn release all its elements. Don't time resource cleanup by
waiting for this to happen. Use a [context manager](./19-context-managers.md).

`sys.getrefcount` includes temporary references in ordinary calls.
Some objects are immortal. [Free-threaded CPython](./35-threads-and-the-gil.md) can
defer counting some references or account for them per thread to
reduce contention. A raw count is a poor test of ownership.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Cycles and weak references

```python
import gc
from weakref import ref


class Ticket:
    pass


ticket = Ticket()
ticket.related = ticket
observe = ref(ticket)
print(observe() is ticket)  # => True
del ticket
gc.collect()
print(observe() is None)  # => True
```

The ticket refers to itself. Its reference count alone can't tell
us that nothing else needs it. A **weak reference** lets us observe
an object without keeping it alive. Read it once into a local name
and check for `None` before use. `WeakValueDictionary` uses this
idea for a lookup table whose entries can disappear.

<details>
<summary><strong>Under the hood</strong> · How can the collector recognize a cycle?</summary>

Conceptually, **CPython** considers tracked objects and discounts
references coming from within that group. Outside references and
the objects reachable from them must survive. The remaining objects
can be examined for finalization and collection. A reachable cycle
is still live.

The standard build's [generational collector](https://docs.python.org/3.15/library/gc.html)
groups tracked objects into three generations. New objects start
in generation zero. Survivors can move up to a generation that
the collector checks less often. `gc.get_stats()` reports activity
for each generation. `gc.collect()` requests a full pass and can
pause useful work. It can't fix a growing cache that still points
to every order.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting bytes

```python
import sys

small = [b"x"]
large = [bytes(100_000)]
print(sys.getsizeof(small) == sys.getsizeof(large))  # => True
print(sys.getsizeof(small[0]) < sys.getsizeof(large[0]))  # => True
```

Here **CPython** allocates one slot in either list. `getsizeof`
measures the list itself, including space for its slots. Following
every reference and adding sizes would count shared objects more
than once unless we remember which objects we've visited.

CPython's allocators can keep released blocks for later reuse.
A standard build typically uses `pymalloc` for small objects.
The free-threaded build uses `mimalloc`. Falling live object
counts needn't cause an immediate drop in process memory. Compare
[allocation snapshots](./39-profiling-and-benchmarking.md#tracking-allocations) over similar
workloads before drawing conclusions.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [36. Processes and interpreters](./36-processes-and-interpreters.md) · [Contents](./README.md#contents) · [38. Testing and debugging](./38-testing-and-debugging.md) →
