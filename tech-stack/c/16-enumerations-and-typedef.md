<a id="readme-top"></a>

## Enumerations and typedef

Use an **enumeration** to give names to integer constants.
Use `typedef` to give a type another name. Both help us read code
without having to remember what a number or a declaration means.

### Naming integer values <sup>C89</sup>

Suppose a ticket can be waiting, ready or collected. Give each
state a name so we can test `state == READY`.

`ticket.c` <sup>C89</sup>

```c
#include <stdio.h>

enum State {
    WAITING,
    READY = 5,
    COLLECTED
};

int main(void)
{
    enum State state = READY;

    printf("%d %d %d\n", WAITING, READY, COLLECTED); /* => 0 5 6 */
    if (state == READY) {
        puts("Call the customer"); /* => Call the customer */
    }
    return 0;
}
```

- Without an explicit value, the first name starts at `0`. Each
  later name adds one to the previous value.
- Every enumerator must have a value representable as an `int`.
  Two names can share a value, but two `case` labels in one
  `switch` cannot have the same value.
- The names are available in their surrounding scope. Prefixes
  such as `ORDER_READY` help avoid collisions.

An enumerator can also supply a constant array bound. For example,
`enum { DAYS = 7 };` lets us declare `int sales[DAYS];`.

**What if another program reads our tickets?** An old ticket
uses `6` for collected. Inserting `CANCELLED` after `READY`
would give that same code to cancelled tickets. Give published
codes explicit values such as `COLLECTED = 6` and `CANCELLED = 7`.
Specify how to store those numbers and how to handle unknown ones.

<details>
<summary><strong>Under the hood</strong> · Does every enumeration take as much space as an <code>int</code>?</summary>

The **name** `READY` is an integer constant of type `int`. The
**variable** `state` has type `enum State`. The implementation
chooses a compatible integer type that can represent the named
values. `sizeof state` can therefore differ from `sizeof READY`.

An enum variable can hold values outside the named set. Validate
a code from a file or command line before treating it as a state.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Type aliases <sup>C89</sup>

Read `typedef` like a declaration in which the name becomes a type
we can use in later declarations.

| Declaration | What can we write next? |
|---|---|
| `typedef unsigned long Cents;` | `Cents price = 250;` |
| `typedef enum State State;` | `State next = READY;` |
| `typedef int Week[7];` | `Week sales = { 0 };` |
| `typedef int *IntPtr;` | `IntPtr left, right;` declares two pointers. |

`Cents` and `unsigned long` name the same type. A second alias
such as `Seconds` for `unsigned long` would still let us mix
prices and times. Use distinct [structure types](./15-structures-and-unions.md)
if the compiler should distinguish them.

**Where does `const` go?** With the alias above, `const IntPtr p`
means `int *const p`. The pointer is fixed. To make the integer
read-only through the pointer, write `const int *p`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Naming a type before it is complete <sup>C89</sup>

A **tag** is the name after `struct`, `union` or `enum`. Tags and
type aliases have separate name spaces, so both can be `Node`.

| Step | Declaration |
|---|---|
| Introduce the tag and alias | `typedef struct Node Node;` |
| Define the members | `struct Node { int value; Node *next; };` |
| Build the end of a list | `Node tail = { 5, NULL };` |

After the first declaration, `Node` is an **incomplete type**.
We can already declare a pointer to it. This lets each node link
to another node. Putting an entire `Node` inside itself would
require an object of unbounded size.

Keep the member definition in a source file and expose only the
first declaration in a [header](./22-header-files-and-modular-programming.md)
when callers only need a pointer to the object.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Designated lookup tables <sup>C99</sup>

C89 already lets us use an enumerator as an array index. C99 adds
a trailing comma after the last enumerator and
[designated initializers](./10-arrays.md) that identify each
array slot by name.

`labels.c` <sup>C99</sup>

```c
#include <stdio.h>

typedef enum {
    SMALL,
    LARGE,
    SIZE_COUNT,
} Size;

int main(void)
{
    const char *labels[SIZE_COUNT] = {
        [LARGE] = "large",
        [SMALL] = "small"
    };
    Size choice = LARGE;

    puts(labels[choice]); /* => large */
    return 0;
}
```

`SIZE_COUNT` gives us the number of choices because the values
start at zero and have no gaps. It sits one past the last valid
index. This trick would give the wrong count for the ticket
states above, where `READY` jumps to `5`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [15. Structures and unions](./15-structures-and-unions.md) · [Contents](./README.md#contents) · [17. Bitwise operations and bit-fields](./17-bitwise-operations-and-bit-fields.md) →
