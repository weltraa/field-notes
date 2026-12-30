<a id='top'></a>

## Functions

A *function* is a named block of code that we can call with arguments.
It can return a value to its caller.

### Function prototypes

A **prototype** declares a function's return type and parameter types.
Make it visible before the call so the compiler can check the arguments.
A **definition** supplies the body.

```c
int max(int, int);          /* Prototype */

int max(int a, int b) {     /* Definition */
  return a > b ? a : b;
}
```

Parameter names are optional in a prototype. A definition with typed
parameters also serves as a prototype for later calls.

| Declaration | Meaning |
|---|---|
| `int f(void);` | Takes no arguments and returns an `int`. |
| `int f();` | Returns an `int`. Parameter count and types are unspecified. |
| `void f(int);` | Takes one `int` and returns no value. |
| `int f(int, ...);` | Takes an `int` followed by optional arguments. |

In C89, calling an undeclared `f` could implicitly declare it as
`extern int f();`. An omitted return type also defaulted to `int`.
C99 removed both rules.

Document the function's **preconditions** (what the caller must ensure)
and **postconditions** (what the function guarantees on return) alongside
its prototype.

`static` gives a function [internal linkage](./05-variables.md#linkage).
When a header defines a `static inline` <sup>C99</sup> function,
each translation unit that includes the header gets its own copy.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Arguments and return values

C passes arguments **by value**. In `max(3, 5)`, the **parameters**
`a` and `b` receive copies of the **arguments** `3` and `5`.
To modify the caller's object, pass
[a pointer to it](./10-pointers.md#addresses-and-values).

- With a prototype, C converts each argument for a named parameter
  to that parameter's type.
- Without a prototype, and for arguments passed through `...`, C applies
  the **default argument promotions**. A `float` becomes a `double`.
  Narrow integer types promote to `int` if it covers their full range,
  otherwise to `unsigned int`.

`return expr;` converts the result to the function's return type and
returns control to the caller. A `void` function can use `return;` or
reach its closing brace.

If a non-`void` function reaches its closing brace and the caller uses
the result, the behavior is undefined. In C99, reaching the end of
`main` is equivalent to `return 0;`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Recursion

A **recursive function** calls itself. Each call has its own parameters
and automatic variables. A **base case** ends the recursion.

```c
int digits(unsigned int n) {
  if (n < 10) {
    return 1;
  }
  return 1 + digits(n / 10);
}
```

Each division by ten removes one digit. `digits(508)` calls `digits(50)`,
which calls `digits(5)`. The calls return `1`, `2` and finally `3`.
Prefer a loop when the number of pending calls could grow very large.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Function pointers

A **function pointer** stores the address of a function. Read from the
name outward. In `*f(int)`, the `()` binds first, so `f` is a function.
In `(*f)(int)`, the parentheses group `*f`, making `f` a pointer.

| Declaration | Read as |
|---|---|
| `int f(int);` | Function taking and returning an `int`. |
| `int *f(int);` | Function taking an `int` and returning an `int*`. |
| `int (*f)(int);` | Pointer to a function taking and returning an `int`. |
| `int (*f[3])(int);` | Array of three such function pointers. |

Given `int is_even(int);`, we can store its address with
`int (*p)(int) = is_even;`. The initializer `&is_even` works too.
Both `p(4)` and `(*p)(4)` call `is_even(4)`.

Check a possibly null pointer before calling it. Calling through an
incompatible function pointer has undefined behavior, even after a cast.
Use `void*` for object pointers. C provides no portable conversion
between `void*` and function pointers.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Callbacks

A **callback** is a function passed to another function through a pointer.
A `typedef` can give the pointer type a name.

```c
typedef int (*Test)(int);

int both(int a, int b, Test test) {
  return test(a) && test(b);
}
```

`both(2, 4, is_even)` passes the function so `both` can test each value.
`is_even(4)` would produce an `int`, which cannot serve as the callback.

A function pointer does not capture local variables. If a callback
needs **context**, pass it separately, often through a `void *context`
parameter. Separate contexts let nested calls keep independent state.
Keep the context alive until the last callback finishes, including
any call still in progress when the callback is unregistered.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sorting with `qsort`

`qsort` from `<stdlib.h>` calls a **comparator** with pointers to two
elements. Return a negative value if the left element comes first,
zero if they compare equal, or a positive value if the right comes first.

```c
int compare_ints(const void *left, const void *right) {
  const int *a = left;
  const int *b = right;

  return (*a > *b) - (*a < *b);
}
```

`qsort(nums, count, sizeof nums[0], compare_ints)` sorts `count`
integers in ascending order. Each comparison yields `0` or `1`, so the
subtraction avoids the signed overflow possible with `*a - *b`.

The comparator must order elements consistently and leave them unchanged.
Equal elements may change relative order. We can reuse the comparator
with `bsearch` on the sorted array.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Variadic functions

A **variadic function** uses `...` after its last named parameter to
accept extra arguments. Its prototype must be visible at each call.

A `va_list` tracks the current position. The caller must communicate
how many arguments to read and which types to expect. A count works
for a known type. [`printf`](./18-standard-input-and-output.md#printing-values)
uses a format string to convey both.

```c
#include <stdarg.h>

int count_nonzero(int count, ...) {
  va_list args;
  int i;
  int result = 0;

  va_start(args, count);
  for (i = 0; i < count; ++i) {
    if (va_arg(args, int) != 0) {
      ++result;
    }
  }
  va_end(args);
  return result;
}
```

`count_nonzero(3, 4, 0, 2)` reads three `int` arguments and returns `2`.

- `va_start` initializes the list using the **last named parameter**.
  Choose a type unchanged by default promotions, such as `int`.
  Avoid `register`, array and function declarations for that parameter.
- `va_arg` reads the next argument and advances the list. Request the
  **promoted type**. For `1.5f`, use `va_arg(args, double)`.
- Reading past the last argument has undefined behavior. Requesting
  an incompatible type can also cause undefined behavior.
- Pair every `va_start` with `va_end` in the same function.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Forwarding and copying arguments

Use `vprintf(format, args)` to forward a `va_list`. Calling
`printf(format, args)` would pass the list as a single argument.
After `vprintf`, finish the list with `va_end`.

| Takes `...` | Takes a `va_list` |
|---|---|
| `printf`, `fprintf`, `sprintf` | `vprintf`, `vfprintf`, `vsprintf` |
| `snprintf` <sup>C99</sup> | `vsnprintf` <sup>C99</sup> |
| `scanf`, `fscanf`, `sscanf` | `vscanf`, `vfscanf`, `vsscanf` <sup>C99</sup> |

To read the arguments twice, declare a second `va_list` and call
`va_copy(copy, args)` <sup>C99</sup> before the first pass. Each list
has its own position and needs its own `va_end` in the same function.
Simple assignment is not portable because `va_list` can be an array type.

In C89, the variadic function can restart from the first extra argument
by calling `va_end` and then `va_start` again.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [07. Control flow](./07-control-flow.md) ·
[Contents](./README.md#contents) ·
[09. Arrays](./09-arrays.md) →
