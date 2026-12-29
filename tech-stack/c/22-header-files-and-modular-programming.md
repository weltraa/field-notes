<a id="readme-top"></a>

## Header files and modular programming

Suppose a shop packs cups into boxes. The checkout and the warehouse
both need to know how many boxes to use. A **header** lets them share
one description of the function. A source file holds the calculation.

### The public interface <sup>C89</sup>

Save these three files in the same directory. Start with the name,
parameter types and return type that callers need to know.

`packing.h` <sup>C89</sup>

```c
#ifndef SHOP_PACKING_H
#define SHOP_PACKING_H

unsigned int boxes_needed(unsigned int cups);

#endif
```

The three directives form an **include guard**. The first inclusion
defines `SHOP_PACKING_H`. Further inclusions in the same translation
unit skip the guarded contents. Use a different guard for each header.

| Put in the header | Keep in the source file |
|---|---|
| Prototypes callers need | Function bodies shared by the whole program |
| Public types and named constants | Private helpers and implementation details |
| An `extern` declaration if shared state is necessary | One definition of that object |

A header should include what its declarations need. For example,
include `<stddef.h>` if the public interface uses `size_t`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The implementation <sup>C89</sup>

Each box holds six cups. The quotient counts full boxes. A nonzero
remainder means we need one more.

`packing.c` <sup>C89</sup>

```c
#include "packing.h"

static const unsigned int capacity = 6;

unsigned int boxes_needed(unsigned int cups)
{
    unsigned int full = cups / capacity;

    return full + (cups % capacity != 0);
}
```

The source file includes its own header so the compiler checks
the definition against the prototype. File-scope `static` keeps
`capacity` private to this [translation unit](./2-compilation-and-linking.md).

<details>
<summary><strong>Under the hood</strong> · Why can't a guard fix a linker error?</summary>

The preprocessor starts over for each `.c` file. A guard can keep
the same header from being processed twice in `packing.c`. It also
lets `checkout.c` read the header once. If the header contained an
ordinary external function definition, both object files could
supply that definition to the linker.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The caller and the build <sup>C89</sup>

The caller uses the public name. It doesn't need to know the box
capacity or how we handle a partially filled box.

`checkout.c` <sup>C89</sup>

```c
#include <stdio.h>
#include "packing.h"

int main(void)
{
    printf("%u\n", boxes_needed(13)); /* => 3 */
    return 0;
}
```

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra -c packing.c checkout.c
gcc packing.o checkout.o -o checkout
./checkout
```

Use quotes for a project header and angle brackets for standard
headers. The exact search paths depend on the implementation.
Compile the two `.c` files separately. Including `packing.c` in
`checkout.c` would copy the implementation into the caller.

| If we change… | Recompile… |
|---|---|
| The capacity in `packing.c` | `packing.c` |
| The message printed by `checkout.c` | `checkout.c` |
| The public prototype in `packing.h` | Both files, after updating the definition and calls |

Link the object files again after rebuilding the affected parts.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### An opaque handle <sup>C89</sup>

Suppose each packing station has its own bin. We want callers to
add cups and ask how much space remains. If callers could edit the
counter directly, each one would have to enforce the capacity.

An **opaque handle** gives them a pointer to a type whose fields
only the library knows. Read the header first. Can we use the bin
without opening `bin.c`?

`bin.h` <sup>C89</sup>

```c
#ifndef SHOP_BIN_H
#define SHOP_BIN_H

typedef struct bin bin;

#ifdef __cplusplus
extern "C" {
#endif

/* Returns a new bin, or NULL for zero capacity or allocation failure. */
bin *bin_create(unsigned capacity);

/* Both operations require a live bin. */
unsigned bin_space(const bin *b);
/* Returns 1 if all cups fit, or 0 without changing the bin. */
int bin_add(bin *b, unsigned cups);

/* Release each successful creation once. Accepts NULL. */
void bin_destroy(bin *b);

#ifdef __cplusplus
}
#endif

#endif
```

The declaration introduces an *incomplete type*. A caller can
store a `bin *` but cannot use `sizeof(bin)` or `b->space`.
The C preprocessor skips the two `__cplusplus` blocks. They let a
[C++23 client](../cpp/23-memory-management-and-raii.md#owning-a-c-handle)
use the same header with C language linkage.

<details>
<summary><strong>Implementation</strong> · Keep the counter private</summary>

`bin.c` <sup>C89</sup>

```c
#include "bin.h"
#include <stdlib.h>

struct bin {
    unsigned space;
};

bin *bin_create(unsigned capacity)
{
    bin *b;

    if (capacity == 0) {
        return NULL;
    }
    b = malloc(sizeof *b);
    if (b != NULL) {
        b->space = capacity;
    }
    return b;
}

unsigned bin_space(const bin *b)
{
    return b->space;
}

int bin_add(bin *b, unsigned cups)
{
    if (cups > b->space) {
        return 0;
    }
    b->space -= cups;
    return 1;
}

void bin_destroy(bin *b)
{
    free(b);
}
```

We could store capacity and a running count instead. The caller
would still ask `bin_space` and the library would still know how
much memory to allocate. Here that flexibility costs one allocation
per bin. A simple [record](./15-structures-and-unions.md) is often
enough when callers can safely work with every field.

</details>

**Test the promise from the caller's side.** An order for four
cups should leave a three-cup bin untouched. A second order for
exactly three should then fit.

`bin_test.c` <sup>C89</sup>

```c
#include "bin.h"
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    bin *b = bin_create(3);
    int passed;

    if (b == NULL) {
        return EXIT_FAILURE;
    }
    passed = bin_add(b, 4) == 0 && bin_space(b) == 3
          && bin_add(b, 3) == 1 && bin_space(b) == 0;
    bin_destroy(b);
    if (!passed) {
        return EXIT_FAILURE;
    }
    puts("Bin checks passed"); /* => Bin checks passed */
    return 0;
}
```

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra -c bin_test.c
gcc -std=c89 -pedantic-errors -Wall -Wextra -c bin.c
gcc bin_test.o bin.o -o bin_test
./bin_test
```

After changing the representation in `bin.c`, repeat the last
three commands. The original `bin_test.o` uses only the public
interface. The same test should pass without recompiling it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Small helpers in a header <sup>C99</sup>

A header can define a small function such as
`static inline int is_empty(unsigned int cups) { return cups == 0; }`.
Each translation unit that includes the header gets its own private
function. This can be useful for a small operation shared by several
files.

`inline` suggests replacing a call with the function body. A compiler
can do that without the keyword or ignore the suggestion. Removing
`static` changes the linkage and the rules for supplying an external
definition. For one shared function, the prototype and source file
above are the simplest arrangement.

Every caller compiles the header's version of `is_empty`. If
the rule changes, rebuild those callers too. Prefer a separate
function body for policies that need to change in one place.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [21. Preprocessor and macros](./21-preprocessor-and-macros.md) · [Contents](./README.md#contents) · [23. Standard input and output](./23-standard-input-and-output.md) →
