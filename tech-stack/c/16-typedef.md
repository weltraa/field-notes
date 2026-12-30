<a id='top'></a>

## Typedef

`typedef` gives an existing type another name. Read the declaration
as usual, then use the declared name as a **type alias**.

### Type aliases

| Declaration | Example use |
|---|---|
| `typedef unsigned long Count;` | `Count n = 0;` |
| `typedef int Row[3];` | `Row values = { 1, 2, 3 };` |
| `typedef int *IntPtr;` | `IntPtr left, right;` declares two pointers. |
| `typedef int (*Test)(int);` | `Test check;` declares a function pointer. |

`Count` and `unsigned long` name the same type. The compiler also
accepts assignments between two aliases of that type. Use distinct
[structure types](./13-structures.md) when mixing values should be
a type error.

With a pointer alias, `const` qualifies the pointer itself.
`const IntPtr p` means `int *const p`. To make the integer read-only
[through the pointer](./10-pointers.md#reading-pointer-types),
write `const int *p`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Incomplete types

A **tag** follows `struct`, `union` or `enum`. Tags and type aliases
occupy separate name spaces, so a structure tag and its alias can
have the same name.

```c
typedef struct Node Node;

struct Node {
  int value;
  Node *next;
};
```

The first declaration introduces `Node` as an alias for the
**incomplete type** `struct Node`. We can already declare a pointer
to it. This lets a node link to another node while its own definition
is still in progress. A node cannot contain itself by value.

After the closing brace, we can define objects and use `sizeof(Node)`.
For an [opaque handle](./02-compilation-and-linking.md#opaque-handles),
publish only the first declaration in a header and keep the member
definition in the source file. Callers can work with `Node *` without
depending on the structure's layout.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [15. Enumerations](./15-enumerations.md) ·
[Contents](./README.md#contents) ·
[17. Standard library](./17-standard-library.md) →
