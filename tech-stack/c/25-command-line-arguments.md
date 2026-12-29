<a id="readme-top"></a>

## Command-line arguments

A program can receive input before it reads its first line.
Suppose we run `./order "green tea" 3` in a shell. The item and
the quantity arrive as two **strings**.

### Counting the arguments <sup>C89</sup>

Use `int main(int argc, char *argv[])` when we want to read the
command line. In this example the shell keeps the quoted words
together and removes the surrounding quotes.

| Expression | Value for this command | Meaning |
|---|---|---|
| `argc` | `3` | Number of argument strings, including the program name here. |
| `argv[0]` | Typically `"./order"` | Program name, possibly an empty string if unavailable. |
| `argv[1]` | `"green tea"` | First argument supplied to the program. |
| `argv[2]` | `"3"` | Second argument, still text. |
| `argv[3]` | `NULL` | End of the pointer array. |

Check the count **before indexing**. C allows `argc` to be zero.
We can rely on `argv[argc]` being a null pointer. When `argc` is
positive, `argv[0]` points to a string.

<details>
<summary><strong>Under the hood</strong> · Where does each string end?</summary>

In a parameter list `char *argv[]` adjusts to `char **argv`.
The outer array holds pointers. Each pointer leads to characters.

- `argv[1][0]` is `'g'`.
- `argv[1][9]` is the null character `'\0'` after `"green tea"`.
- `argv[argc]` is a null **pointer**. There is no string to read there.

This explains why we use `argc` to count arguments and `strlen`
to measure one of the [strings](./13-characters-and-strings.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a quantity <sup>C89</sup>

We accept a quantity from 1 to 100. A successful conversion needs
to consume the entire argument, so `3cups` should fail.

`order.c` <sup>C89</sup>

```c
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
    char *end;
    long quantity;

    if (argc != 3) {
        fputs("Usage: order ITEM QUANTITY\n", stderr);
        return EXIT_FAILURE;
    }

    errno = 0;
    quantity = strtol(argv[2], &end, 10);
    if (end == argv[2] || *end != '\0' || errno == ERANGE ||
        quantity < 1 || quantity > 100) {
        fputs("Enter a quantity from 1 to 100.\n", stderr);
        return EXIT_FAILURE;
    }

    printf("%ld x %s\n", quantity, argv[1]); /* => 3 x green tea */
    return 0;
}
```

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra order.c -o order
./order "green tea" 3
```

`strtol` reads a `long` in base ten. It accepts leading whitespace
and an optional sign. The address `&end` lets it tell us where it
stopped. The final check rejects trailing characters, including
spaces.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Diagnosing bad input <sup>C89</sup>

| Try this quantity | What happens? |
|---|---|
| `""` | No digits were read, so `end == argv[2]`. |
| `3cups` | `*end` is `'c'`. There is text left over. |
| A number too large for `long` | The conversion sets `errno` to `ERANGE`. |
| `0` or `101` | The conversion worked. The order is outside our allowed range. |
| `010` | Base ten gives us ten, even with the leading zero. |

`atoi` gives us no reliable way to check these failures.
If the target type is `long long`, use `strtoll` <sup>C99</sup>
with the same checks. For a narrower target, check its
[limits](./3-data-types-and-limits.md) before converting.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [24. Files and streams](./24-files-and-streams.md) · [Contents](./README.md#contents) · [26. Error handling and assertions](./26-error-handling-and-assertions.md) →
