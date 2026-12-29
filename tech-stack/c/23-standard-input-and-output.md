<a id="readme-top"></a>

## Standard input and output

Include `<stdio.h>` to work with **streams**. A hosted program
starts with three standard streams. The shell can connect each
of them to a terminal, a file or another program.

| Stream | Typical use | Example |
|---|---|---|
| `stdin` | Read a request | `getchar()` |
| `stdout` | Write the result | `puts("Ready")` |
| `stderr` | Report a problem | `fputs("Missing item\n", stderr)` |

### Printing values <sup>C89</sup>

A `printf` format contains text and conversion instructions.
Each conversion needs an argument of the expected type.

`print_label.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int id = 7;
    double price = 2.5;

    printf("#%03d %s $%.2f\n", id, "tea", price); /* => #007 tea $2.50 */
    return 0;
}
```

- `%03d` pads with zeros to a **minimum width** of three.
  A four-digit number still prints all four digits.
- `%.2f` prints two digits after the decimal point.
- `printf` returns the number of characters printed, or a
  negative value on error. `puts` adds a newline automatically.
- For text supplied by a user, use `printf("%s", text)` or
  `fputs(text, stdout)`. Keep control of the format string.

| Value | `printf` conversion |
|---|---|
| `int`, `unsigned int` | `%d`, `%u` |
| `long`, `unsigned long` | `%ld`, `%lu` |
| `unsigned int` in hexadecimal | `%x` or `%X` |
| `double`, `long double` | `%f`, `%Lf` |
| Character, string, literal percent sign | `%c`, `%s`, `%%` |
| Object pointer converted to `void *` | `%p` |
| `size_t`, `ptrdiff_t` | `%zu`, `%td` <sup>C99</sup> |
| `long long`, `unsigned long long` <sup>C99</sup> | `%lld`, `%llu` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading characters and lines <sup>C89</sup>

`getchar()` reads one character from `stdin`. Store its result in
an `int` and compare it with `EOF` before using it as a character.

<details>
<summary><strong>Under the hood</strong> · Why does a character reader return an <code>int</code>?</summary>

The library returns a byte converted from `unsigned char` to `int`,
or the negative sentinel `EOF`. On common systems the byte values
range from 0 to 255 and `EOF` is −1. Storing the result in a
`char` first can lose that distinction.

</details>

For a line of text, declare `char line[80];` and call
`fgets(line, sizeof line, stdin)`.

1. Check the return value. `NULL` signals a read error or end of
   input before any characters were read. Test `ferror(stdin)`
   to identify a read error.
2. On success we have up to 79 characters followed by `'\0'`.
   If `fgets` read a newline, it kept it.
3. A missing newline can mean there's more of the line to read,
   or the final line had no newline. Decide whether to collect
   the rest or reject an overlong line.

Avoid `gets`. It has no way to know the capacity of our array.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Scanning fields <sup>C89</sup>

`scanf` reads from `stdin`. `sscanf` applies the same format
rules to a string, so we can read a line first and parse it
separately.

| Destination | Conversion | Argument |
|---|---|---|
| `int count;` | `%d` | `&count` |
| `float price;` | `%f` | `&price` |
| `double price;` | `%lf` | `&price` |
| `char item[8];` | `%7s` | `item` |
| `char initial;` | `%c` | `&initial` |

**Why `%7s`?** We leave room for a final `'\0'`. The array name
already supplies a pointer to the first character. `%c` reads
a character without adding a terminator or skipping whitespace.
Use `" %c"` to skip whitespace first.

For `sscanf("tea 3", "%7s %d", item, &count)`, check for exactly
two assignments. A matching failure may leave unread input in
`stdin` when using `scanf`. For numbers of unknown range, read
text and use [`strtol`](./25-command-line-arguments.md).
A numeric conversion that cannot fit in its destination has
undefined behavior with `scanf`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Formatting into a buffer <sup>C99</sup>

`snprintf` takes the total buffer capacity, including room for
the terminator. It reports how many characters the complete
result would need, excluding that terminator.

`buffer.c` <sup>C99</sup>

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    char label[8];
    int needed = snprintf(label, sizeof label, "%s-%d", "tea", 12);

    if (needed < 0 || (size_t)needed >= sizeof label) {
        return EXIT_FAILURE;
    }
    puts(label); /* => tea-12 */
    return 0;
}
```

A negative result indicates an encoding error. If the result
equals or exceeds the capacity, the full string did not fit.
C89's `sprintf` has no size argument. Use it only when we can
prove the entire output fits before the call.

**What if the caller needs the exact size?** <sup>C99</sup>
`snprintf(NULL, 0, "%s-%d", "tea", 12)` returns `6` without
writing anything. Allow seven bytes for the complete string.
For variable input, check for a negative result and ensure the
count plus one fits in `size_t` before allocating. Check the
second call too. A size query costs a second formatting pass, so
use a single call when a small fixed buffer already covers the input.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [22. Header files and modular programming](./22-header-files-and-modular-programming.md) · [Contents](./README.md#contents) · [24. Files and streams](./24-files-and-streams.md) →
