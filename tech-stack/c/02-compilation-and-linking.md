<a id='top'></a>

## Compilation and linking

### Building with GCC

To build and run [a single source file](./01-program-structure.md#entry-point)
in a shell, use the following commands.

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra hello.c -o hello
./hello
```

| Option | Purpose |
|---|---|
| `-std=c89`, `-std=c99` | Select the C dialect. |
| `-pedantic-errors` | Treat required diagnostics as errors. |
| `-Wall -Wextra` | Enable two groups of warnings. |
| `-g` | Include debugging information. |
| `-o hello` | Name the output file. |

A clean build can still contain undefined behavior.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Translation units

A **translation unit** is a source file after preprocessing, including
the contents of its headers. Each unit can be compiled separately.
GCC can save the intermediate output of each stage.

| Command | Result |
|---|---|
| `gcc -E hello.c -o hello.i` | Preprocessed source with macros expanded. |
| `gcc -S hello.i -o hello.s` | Assembly code for the target. |
| `gcc -c hello.s -o hello.o` | An object file with code and references. |
| `gcc hello.o -o hello` | An executable linked with the needed libraries. |

A [prototype](./08-functions.md#function-prototypes) lets the compiler
check a call whose definition lives elsewhere. The **linker** resolves
references across object files and libraries. With shared libraries,
the loader may finish resolving addresses at runtime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Headers and source files

Put public prototypes, types and named constants in a **header**.
Include any headers its declarations need. Use quotes for project
headers and angle brackets for standard headers. The implementation
determines the search paths.

**`range.h`**

```c
#ifndef EXAMPLE_RANGE_H
#define EXAMPLE_RANGE_H

int in_range(int n, int low, int high);

#endif
```

The **include guard** prevents repeated inclusion within one translation
unit. Each source file starts preprocessing independently, so a guard
cannot prevent duplicate definitions across files. For a shared object,
use an [`extern` declaration](./05-variables.md#sharing-a-variable-with-extern)
in the header and one definition in a source file.

**`range.c`**

```c
#include "range.h"

int in_range(int n, int low, int high) {
  return low <= n && n <= high;
}
```

Include the module's own header so the compiler can check each definition
against its prototype. Give private helpers internal linkage with `static`.

**`main.c`**

```c
#include <stdio.h>
#include "range.h"

int main(void) {
  printf("%d\n", in_range(4, 1, 5));  /* => 1 */
  return 0;
}
```

Compile each source file into its own object file, then link them.

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra -c range.c main.c
gcc range.o main.o -o check
./check
```

After editing a source file, recompile it and relink. After changing a
header, recompile every source file that includes it, even indirectly.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Inline functions <sup>C99</sup>

A header can define a small helper with `static inline`. Each translation
unit gets its own private function. The compiler decides whether to
substitute the body at a call site. Removing `static` changes the rules
for providing an external definition. For one shared function, use a
prototype in the header and a definition in a source file.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Opaque handles

An **opaque handle** is a pointer to a type whose layout the library
keeps private. The header declares an
[incomplete type](./16-typedef.md#incomplete-types) and its operations.

**`bin.h`**

```c
#ifndef EXAMPLE_BIN_H
#define EXAMPLE_BIN_H

typedef struct bin bin;

#ifdef __cplusplus
extern "C" {
#endif

bin *bin_create(unsigned capacity);
unsigned bin_space(const bin *b);
int bin_add(bin *b, unsigned amount);
void bin_destroy(bin *b);

#ifdef __cplusplus
}
#endif
#endif
```

Callers can store a `bin *` and pass it back. Accessing its members or
using `sizeof(bin)` requires the complete definition in `bin.c`.
The `__cplusplus` guards give C++ callers C language linkage.

**`bin.c`**

```c
#include "bin.h"
#include <stdlib.h>

struct bin {
  unsigned space;
};

bin *bin_create(unsigned capacity) {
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

unsigned bin_space(const bin *b) {
  return b->space;
}

int bin_add(bin *b, unsigned amount) {
  if (amount > b->space) {
    return 0;
  }
  b->space -= amount;
  return 1;
}

void bin_destroy(bin *b) {
  free(b);
}
```

Check the contract through the public functions. `bin_create` returns
`NULL` for zero capacity or allocation failure. Given a live bin with
three spaces, adding four must fail and leave three spaces available.
Adding three must then succeed. Pair each successful creation with
one call to `bin_destroy`.

Use a library prefix to avoid name clashes. For C89 portability, keep
external names distinct within the first six characters, ignoring case.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Build errors

| Symptom | What to check |
|---|---|
| Header missing | Name, search paths and choice of quotes or brackets. |
| Syntax error | The previous line may lack a semicolon, quote or brace. |
| Undeclared function | Include its header before the call. |
| Undefined reference | Link the defining object or library. |
| Multiple definitions | Look for a body in a header or a repeated object. |

When a separate math library is required, include `<math.h>` for the
declaration of `sqrt` and link with `gcc main.o -lm -o app`. Library
order can matter. Place the library after the objects that need it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Library compatibility

The **API** (application programming interface) describes public names,
types and behavior. The **ABI** (application binary interface) specifies
how compiled code exchanges data on a platform, including calling
conventions and object layout.

- Check **source compatibility** by building existing source with the
  new headers.
- Check **binary compatibility** by linking and running an existing
  object file with the new library. A matching symbol name alone
  cannot verify the ABI.
- Check **behavioral compatibility** by running the original tests,
  including boundary cases.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [01. Program structure](./01-program-structure.md) ·
[Contents](./README.md#contents) ·
[03. Preprocessor and macros](./03-preprocessor-and-macros.md) →
