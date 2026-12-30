<a id='top'></a>

## Program structure

### Entry point

In a **hosted** environment, startup code calls `main`. A **freestanding**
environment, such as a microcontroller, can use a different entry point.

```c
#include <stdio.h>

int main(void) {
  puts("Hello");  /* => Hello */
  return 0;
}
```

`int main(void)` takes no arguments. `puts` writes a line to `stdout`.
Returning from the initial call to `main` flushes buffered output and
reports the program's
[exit status](./19-error-handling-and-assertions.md#leaving-the-program)
to the host. Zero signals success.

In C99, reaching the closing brace of `main` returns zero. Write an
explicit `return 0;` for C89 compatibility.

Save the example as `hello.c` to
[build it with GCC](./02-compilation-and-linking.md#building-with-gcc).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading a source file

- A **preprocessing directive** such as `#include <stdio.h>` ends at
  the next unescaped newline. This one makes the declaration of `puts`
  available.
- **Identifiers** name functions, variables and other entities.
  [Keywords](./05-variables.md#identifiers-and-keywords) such as `int`
  and `return` have reserved meanings.
- Braces group declarations and statements into a **block**. In C89,
  declarations precede the statements in each block. C99 lets us mix them.
- An [expression](./06-expressions.md) can compute a value or have a side
  effect. A semicolon turns a call such as `puts("Hello")` into a statement.
- A `/* ... */` comment can span several lines. These comments cannot
  nest. A `//` comment <sup>C99</sup> runs to the end of the line.

Older C89 code may omit the return type in a function definition.
It defaults to `int`. C99 requires an explicit type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Command-line arguments

Use `int main(int argc, char *argv[])` to receive arguments. In this
parameter list, `char *argv[]` adjusts to `char **argv`.

| Expression | Meaning |
|---|---|
| `argc` | Number of argument strings. It can be zero. |
| `argv[0]` | If `argc > 0`, the program name or `""` if unavailable. |
| `argv[i]` | For `1 <= i && i < argc`, an argument supplied to the program. |
| `argv[argc]` | A null pointer marking the end of the list. |

Check `argc` before accessing an argument. Each string ends with the
null character `'\0'`. In a shell, `./show 010 "two words"` typically
gives `argc == 3`, with `"010"` in `argv[1]` and `"two words"` in `argv[2]`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Numeric arguments

Use `strtol` from `<stdlib.h>` to convert a string to a `long`. Declare
`char *end;` and check `argc > 1` before calling
`strtol(argv[1], &end, 10)`. Base ten makes `"010"` equal to ten.
Leading whitespace and an optional sign are accepted.

To accept only a complete number, reject `end == argv[1]` (no digits)
or `*end != '\0'` (trailing characters). Check for
[range errors](./19-error-handling-and-assertions.md#reading-errno)
and verify the allowed range before converting to a narrower type.
`atoi` cannot reliably report these failures. For a `long long`, use
`strtoll` <sup>C99</sup> with the same checks.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

[Contents](./README.md#contents) ·
[02. Compilation and linking](./02-compilation-and-linking.md) →
