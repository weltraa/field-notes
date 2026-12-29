<a id="readme-top"></a>

## Names, identity and mutability

A variable is a **name**. Assigning a value to the name creates a
**binding** between that name and an object. Two names can refer
to the same object.

### Binding a name

```python
order = ["tea"]
ticket = order
ticket.append("milk")
print(order)  # => ['tea', 'milk']

ticket = ["ice"]
print(order)  # => ['tea', 'milk']
del order
print(ticket)  # => ['ice']
```

The first two names are **aliases**. Calling `append` changes the
list both names refer to. The second assignment to `ticket` changes
which list that name refers to. `del order` removes a binding.
Other references, if any, keep the object [alive](./37-runtime-and-memory.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Identity and equality

```python
first = ["tea"]
second = ["tea"]
third = first
print(first == second)  # => True
print(first is second)  # => False
print(first is third)  # => True
print(id(first) == id(third))  # => True
```

| Question | Test |
|---|---|
| Do they compare equal? | `a == b` lets the types define [equality](./24-special-methods.md#equality-and-hashing). |
| Are they the same object? | `a is b` checks identity. |
| Did we get the special value `None`? | `a is None`. An empty list is different from a missing list. |

<details>
<summary><strong>Under the hood</strong> · Can we use an ID as a permanent ticket number?</summary>

`id` is unique among live objects and stays fixed during an object's
lifetime. **CPython** uses its address and can reuse that address
after the object dies. It can also share some equal integers and
strings. Comparing prices with `is` might appear to work for one
pair and fail for another. Use `==` for prices.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Mutating or replacing an object

```python
items = ["tea"]
saved = items
items += ["milk"]
print(saved)  # => ['tea', 'milk']

extras = ["ice"]
items = items + extras
print(saved)  # => ['tea', 'milk']
print(items)  # => ['tea', 'milk', 'ice']
```

List `+=` extends the original. List `+` allocates a new list and
copies the references from both inputs. For immutable objects such
as integers, `+=` binds the name to the result of the addition.

**Can an assignment fail after changing an object?** A tuple
prevents us from replacing a slot. It doesn't prevent us from
editing a list stored in that slot.

```python
ticket = (42, ["tea"])
try:
    ticket[1] += ["ice"]
except TypeError:
    print(ticket)  # => (42, ['tea', 'ice'])
```

The list extends itself first. Python then tries to store the
result back into `ticket[1]`. That second step fails. Use
`ticket[1].append("ice")` to express just the edit, or put a tuple
of items inside the ticket to keep both levels immutable.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Shallow and deep copies

```python
from copy import deepcopy

extras = ["ice"]
orders = [extras, extras]
shallow = orders.copy()
deep = deepcopy(orders)

extras.append("milk")
print(shallow[0])  # => ['ice', 'milk']
print(deep[0])  # => ['ice']
print(deep[0] is deep[1])  # => True
```

A **shallow copy** of this list allocates the outer list and copies
two references. Even `tuple(orders)` would still refer to
the same `extras` list twice.

`deepcopy` recursively copies the lists. It remembers objects it
has already copied, so it copies `extras` once and can handle
cycles. This can visit an entire graph and keep a table of copies.
When only one row needs to change, consider copying just that row
and the outer container.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Objects and data types](./2-objects-and-data-types.md) · [Contents](./README.md#contents) · [4. Variables and scope](./4-variables-and-scope.md) →
