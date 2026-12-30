<a id='top'></a>

## Enumerations

An *enumeration* defines an integer type and gives names to a set
of integer constants. Each name is an **enumerator**.

### Naming integer values

```c
enum State {
  STATE_IDLE,
  STATE_BUSY = 5,
  STATE_DONE
};

enum State state = STATE_BUSY;
```

By default, the first enumerator has value `0`. Each later enumerator
without an explicit value takes the previous value plus one. Here
the values are `0`, `5` and `6`. Each value must fit in an `int`.

Enumerator names enter the surrounding scope. A prefix such as
`STATE_` helps avoid collisions. Two names may share a value.
Within a single `switch`, each
[`case` label](./07-control-flow.md#selecting-a-case) needs a distinct value.

An enumerator can also supply a constant array bound. With
`enum { DAYS = 7 };`, we can declare `int counts[DAYS];`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Enumeration types and external codes

`STATE_BUSY` has type `int`. The variable `state` has type `enum State`.
The implementation chooses a compatible integer type that can
represent all the enumerator values. As a result, `sizeof state`
can differ from `sizeof STATE_BUSY`.

An enumeration variable may hold values outside the named set.
Validate external codes before using them. For codes stored in a
file or sent between programs, assign each value explicitly and
specify its encoding. Inserting a new enumerator before `STATE_DONE`
would otherwise change the meaning of code `6`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Designated lookup tables <sup>C99</sup>

Both editions allow enumerators as array indices. C99 adds an
optional trailing comma after the last enumerator and
[designated initializers](./09-arrays.md#designated-initializers-c99)
that let us name the index for each entry.

```c
enum Direction { DIR_LEFT, DIR_RIGHT, DIR_COUNT, };

const char *labels[DIR_COUNT] = {
  [DIR_RIGHT] = "right",
  [DIR_LEFT] = "left"
};
```

`labels[DIR_LEFT]` yields `"left"` regardless of initializer order.
`DIR_COUNT` equals the number of choices because the indices start
at zero and increase by one. It is one past the last valid index.
The same counting technique fails when the values have gaps.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [14. Unions](./14-unions.md) ·
[Contents](./README.md#contents) ·
[16. Typedef](./16-typedef.md) →
