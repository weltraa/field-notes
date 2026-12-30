<a id='top'></a>

## Structures

A *structure* groups related values into one object. Its **members**
can have different types and hold values at the same time.
A [union](./14-unions.md) lets members share storage.

### Defining and copying a structure

```c
struct Sample {
  char unit;
  int value;
};

struct Sample a = { 'C', 20 };
struct Sample *p = &a;
```

`Sample` is the **tag**. The type is `struct Sample`. The initializer
sets the members in declaration order.

| Expression | Meaning |
|---|---|
| `a.value` | Access the member directly. |
| `p->value` | Access it through `p`. Equivalent to `(*p).value`. |

Given another `struct Sample b`, the assignment `b = a` copies the
member values. Functions can also receive and return structures
[by value](./08-functions.md#arguments-and-return-values).

Assignment copies a fixed array member in full. For a pointer member,
it copies the address, so both structures can refer to the same data.
If the data was dynamically allocated, decide who will free it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Layout and padding

The compiler may insert **padding** between members or at the end
of a structure to satisfy alignment requirements. `sizeof(struct Sample)`
includes that padding. The `offsetof` macro from `<stddef.h>` gives a
member's offset in bytes, as in `offsetof(struct Sample, value)`.

C provides no `==` for entire structures. Compare the members that
matter. `memcmp` can report a difference in padding even when the
members have equal values.

Changing a public structure can change member offsets and the spacing
between array elements. Rebuild code that depends on the layout or
hide the definition behind an
[opaque handle](./02-compilation-and-linking.md#opaque-handles).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Designated initializers and compound literals <sup>C99</sup>

A **designated initializer** names a member with `.member = value`.
We can list members in any order. Omitted arithmetic members start
at zero and omitted pointer members start as null pointers.

```c
struct Sample room = { .value = 20, .unit = 'C' };

void reset(struct Sample *s) {
  *s = (struct Sample){ .unit = 'C' };
}
```

A **compound literal** creates an unnamed object using a type in
parentheses followed by an initializer in braces. Here `reset`
copies its value into `*s`, setting `unit` to `'C'` and `value` to
zero. We can also pass a compound literal directly to a function.

If we take its address, its lifetime matters. Inside a function the
object lives until execution leaves the enclosing block. At file
scope it lasts for the whole program.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Flexible array members <sup>C99</sup>

A **flexible array member** lets one allocation hold a fixed header
and a variable number of elements. The array has no declared bound
and must come last, after at least one named member.

```c
#include <stdint.h>
#include <stdlib.h>

struct Packet {
  size_t length;
  unsigned char data[];
};

struct Packet *new_packet(size_t n) {
  struct Packet *p;

  if (n > SIZE_MAX - sizeof *p) {
    return NULL;
  }
  p = malloc(sizeof *p + n);
  if (p != NULL) {
    p->length = n;
  }
  return p;
}
```

`sizeof *p` covers the fixed part and any padding. Each `unsigned char`
occupies one byte, so we add `n` bytes after checking for overflow.
The caller must check for `NULL` and fill the data before reading it.
[Free the packet](./12-dynamic-memory-management.md#ownership-and-cleanup)
when it is no longer needed.

Structure assignment does not reliably copy the extra elements.
Copy them separately into a destination with enough space. A structure
with a flexible array member cannot be an array element or a member
of another structure.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Bit-fields

A **bit-field** specifies the width of an integer member in bits.

```c
struct Flags {
  unsigned int mode : 2;
  unsigned int active : 1;
};
```

`mode` holds values from 0 to 3 and `active` holds 0 or 1. Use
`unsigned int` or `signed int` explicitly because the signedness of
a plain `int` bit-field is implementation-defined. A one-bit flag
can also use `_Bool` <sup>C99</sup>.

We can read and write a bit-field. We cannot take its address or
apply `sizeof` to it. Packing and bit order vary by implementation.
For a file format with fixed bit positions, use
[masks and shifts](./06-expressions.md#bitwise-operators).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [12. Dynamic memory management](./12-dynamic-memory-management.md) ·
[Contents](./README.md#contents) ·
[14. Unions](./14-unions.md) →
