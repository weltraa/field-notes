<a id='top'></a>

## Unions

A *union* gives several members the same storage. It can hold the
value of one member at a time. Its size accommodates the largest
member and may include padding.

### Sharing storage

```c
union Number {
  int integer;
  double real;
};

union Number n = { 42 };
```

A positional initializer sets the first member, so `n.integer` is
`42`. To initialize a different member by name, use a designated
initializer <sup>C99</sup> such as `union Number x = { .real = 2.5 };`.

Assigning `n.real = 2.5;` replaces the stored integer. To convert
the new value to an integer, use `(int)n.real`. Reading `n.integer`
at this point has different consequences.

- In C89, the behavior is implementation-defined.
- In C99, the read interprets the stored bytes as an `int`. If the
  bit pattern represents no valid `int` (a **trap representation**),
  the behavior is undefined.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Tagged unions

A union keeps no record of which member we last wrote. A **tagged
union** pairs the union with an [enumeration](./15-enumerations.md)
inside a [structure](./13-structures.md).

```c
enum Kind { KIND_INTEGER, KIND_REAL };

struct Value {
  enum Kind kind;
  union Number data;
};

double as_double(struct Value v) {
  if (v.kind == KIND_INTEGER) {
    return v.data.integer;
  }
  return v.data.real;
}
```

Keep `kind` in sync with the member we write. The function assumes
a valid tag and reads only the corresponding member.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [13. Structures](./13-structures.md) ·
[Contents](./README.md#contents) ·
[15. Enumerations](./15-enumerations.md) →
