<a id="readme-top"></a>

## Functions and prototypes

A **function** gives a name to a piece of work. Its **prototype**
tells us which arguments it takes and what type of value it returns.
We can call it before we reach its definition.

### Reading a prototype <sup>C89</sup>

How many cups will we have after a delivery? We can give the
compiler the function's interface first and put the calculation
below `main`.

`delivery.c` <sup>C89</sup>

```c
#include <stdio.h>

int restock(int current, int incoming);

int main(void)
{
    int cups = 7;
    int updated = restock(cups, 3);

    printf("%d %d\n", cups, updated);  /* => 7 10 */
    return 0;
}

int restock(int current, int incoming)
{
    current += incoming;
    return current;
}
```

| Part | Role |
|---|---|
| `int restock(int current, int incoming);` | Prototype. Both parameters and the return value have type `int`. |
| `restock(cups, 3)` | Call. The two arguments supply values for the parameters. |
| `int restock(int current, int incoming)` followed by a body | Definition. The body says what the function does. |
| `return current;` | End the call and send a value back to the caller. |

Parameter names help the reader but can be omitted in a prototype.
`int restock(int, int);` describes the same function. If we move
the full definition above `main`, it supplies the prototype too.

**What does the prototype leave out?** An application programming
interface (API) also needs a **contract**. Document it next to
the declaration so callers can use the function without reading
its body.

- **Before the call** (precondition), both counts must be
  nonnegative and their sum must fit in an `int`. Once we know
  both are nonnegative, check `incoming <= INT_MAX - current`
  using `<limits.h>`.
- **After the call** (postcondition), we get the new count and
  the caller's original count stays unchanged.

If invalid deliveries are routine, let the function
[report failure](./26-error-handling-and-assertions.md#recognizing-failure-c89)
before adding.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Arguments and return values <sup>C89</sup>

C passes arguments **by value**. In our example, `current` starts
with a copy of `cups`. Changing `current` leaves `cups` at seven.
We can store the result ourselves with `cups = restock(cups, 3);`.

<details>
<summary><strong>Under the hood</strong> · How can a function change the caller's data?</summary>

Pass the address of the object. In a call such as `restock_at(&cups, 3)`,
a parameter declared `int *current` receives a copy of that address.
Both sides can now reach the same `int`. The statement `*current += 3;`
updates the caller's object. Assigning a new address to `current`
would change only the local [pointer](./11-pointers.md).

</details>

- With a prototype, C converts each argument for a named parameter
  to the declared type. The expression in `return` is converted to
  the return type too.
- A function returning `void` can use `return;` to leave early or
  simply reach its closing brace.
- In a function returning a value, provide one on every normal path.
  Using a missing result has undefined behavior. Reaching the end
  of `main` returns zero in <sup>C99</sup>.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Empty parameter lists and older code <sup>C89</sup>

| Declaration | What the compiler knows |
|---|---|
| `int next_ticket(void);` | Takes no arguments and returns an `int`. |
| `int next_ticket();` | Returns an `int`. This declaration gives no parameter information in either edition. |
| `void print_ticket(int number);` | Takes one `int` and returns no value. |
| `int sum(int count, ...);` | Takes a fixed argument followed by [variable arguments](./20-variadic-functions.md). |

**Why insist on a prototype?** Without one, C applies default
argument promotions. A `float` becomes `double` and small integers
undergo [integer promotion](./6-type-conversions-and-casting.md).
The compiler has no parameter list to check against the call.

C89 could assume an undeclared function returned `int` and also
allowed certain declarations to omit the type. Both shortcuts were
removed in <sup>C99</sup>. Write the return type explicitly and
make a prototype visible before the call.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Recursion <sup>C89</sup>

A function can call itself. To count the decimal digits of a whole
number, stop at one digit. Otherwise, drop the last digit and count
what remains.

`digits.c` <sup>C89</sup>

```c
#include <stdio.h>

static int digits(unsigned int n)
{
    if (n < 10) {
        return 1;
    }
    return 1 + digits(n / 10);
}

int main(void)
{
    printf("%d\n", digits(508U));  /* => 3 */
    printf("%d\n", digits(0U));    /* => 1 */
    return 0;
}
```

The calls receive `508`, `50` and `5`. They return `1`, `2` and
finally `3` as each caller finishes. Each call has its own `n`.
Prefer a loop when the number of pending calls might grow very large.

Here `static` keeps the function private to this translation unit.
For small helpers shared through a header, see
[`static inline`](./22-header-files-and-modular-programming.md) <sup>C99</sup>.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Control flow](./7-control-flow.md) · [Contents](./README.md#contents) · [9. Scope, linkage and storage duration](./9-scope-linkage-and-storage-duration.md) →
