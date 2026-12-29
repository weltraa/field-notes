<a id="readme-top"></a>

## Compilation and linking

A source file is text. An executable is something the system can
run. When a build fails, knowing which step failed tells us where
to look first.

### Building a program <sup>C89</sup>

We want to print the number of cups in three boxes of six.
The preprocessor will replace `CUPS_PER_BOX` before the compiler
checks the multiplication.

`boxes.c` <sup>C89</sup>

```c
#include <stdio.h>

#define CUPS_PER_BOX 6

int main(void)
{
    int boxes = 3;

    printf("%d\n", boxes * CUPS_PER_BOX); /* => 18 */
    return 0;
}
```

These commands use GCC. Choose one build command, then run `./boxes`.
The compiler options and filenames are conventions of these tools.

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra boxes.c -o boxes
gcc -std=c99 -pedantic-errors -Wall -Wextra boxes.c -o boxes
```

| Option | Why use it? |
|---|---|
| `-std=c89` <sup>C89</sup> | Check the original ANSI C dialect. |
| `-std=c99` <sup>C99</sup> | Allow the language and library additions covered in this guide. |
| `-pedantic-errors` | Treat required diagnostics as errors, including many uses of extensions. |
| `-Wall -Wextra` | Enable two groups of useful warnings. |
| `-o boxes` | Name the output file. |
| `-g` | Include information for a debugger. |

Strict options help catch mistakes. They can't prove a program is
portable or free of [undefined behavior](./28-undefined-behavior-and-portability.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Following one file <sup>C89</sup>

GCC can stop at each of these points. Run the commands in order to
see what the next step receives.

```sh
gcc -std=c89 -E boxes.c -o boxes.i
gcc -std=c89 -S boxes.i -o boxes.s
gcc -c boxes.s -o boxes.o
gcc boxes.o -o boxes
./boxes
```

| Step | Output | What changed? |
|---|---|---|
| Preprocessing | `boxes.i` | Header contents are included and `CUPS_PER_BOX` becomes `6`. |
| Compilation | `boxes.s` | The compiler checks types and produces assembly for the target. |
| Assembly | `boxes.o` | The assembler produces an object file with machine code and references. |
| Linking | `boxes` | The linker combines object files and resolves references using available definitions and libraries. |

<details>
<summary><strong>Under the hood</strong> · Why can an object file refer to a function it doesn't contain?</summary>

Including `<stdio.h>` tells the compiler how to call `printf`.
The compiler can prepare that call while leaving its destination
for the linker. For a shared library, the system's loader can finish
resolving the address when the program runs.

C calls a source file after preprocessing a **translation unit**.
Each unit can be compiled separately. An implementation can combine
steps without writing any intermediate files to disk.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Finding a build error <sup>C89</sup>

| Symptom | First thing to check |
|---|---|
| Header not found | Check the spelling, include path and choice of quotes or angle brackets. |
| Syntax error before a valid line | Look one line earlier for a missing `;`, quote or brace. |
| Function called without a declaration | Include its header or put a matching prototype before the call. An implicit declaration is no longer allowed <sup>C99</sup>. |
| Undefined reference | Did we link the file that defines the function? Does the library appear after the object that needs it? |
| Multiple definitions | Check for a definition in a shared header or an object file listed twice. |

For example, include `<math.h>` so the compiler sees the declaration
of `sqrt`. On systems with a separate math library, pass `-lm` to
GCC when linking.
The [modular program](./22-header-files-and-modular-programming.md)
shows how to build and link two source files.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Changing a library <sup>C89</sup>

Suppose a checkout program uses [`boxes_needed`](./22-header-files-and-modular-programming.md#the-public-interface-c89).
Its **API** describes what the caller can use and expect. The
**ABI** (application binary interface) describes how compiled code
exchanges arguments and results on a particular platform.

| Will the old client still work? | What to check |
|---|---|
| Source compatibility | Compile the old `checkout.c` with the new header. Renaming `boxes_needed` without keeping its old name breaks the call. |
| Binary compatibility | Link the original `checkout.o` with the new library. Changing a parameter type can break the calling convention even if the linker finds the name. |
| Behavioral compatibility | Run the old tests. If six cups should fill one box, check `0`, `6` and `7` cups. A new capacity can change the result while both builds succeed. |

If customers need a choice of capacity, add a separate operation
and keep `boxes_needed` as a wrapper using six. Test both entry
points. A successful link alone cannot verify the ABI.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Data types and limits](./3-data-types-and-limits.md) →
