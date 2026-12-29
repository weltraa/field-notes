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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [21. Preprocessor and macros](./21-preprocessor-and-macros.md) · [Contents](./README.md#contents) · [23. Standard input and output](./23-standard-input-and-output.md) →
