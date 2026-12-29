<a id="readme-top"></a>

## Characters and strings

A C **string** is a sequence of characters ending at the first
null character, `'\0'`. A `char` array becomes a usable string
when it contains that terminator.

### Characters and literals <sup>C89</sup>

| Expression | Meaning |
|---|---|
| `'A'` | An ordinary character constant. In C its type is `int`. |
| `"A"` | An array containing `'A'` and `'\0'`. |
| `'0'` | The printable digit zero. |
| `'\0'` | The character with value zero, marking the end of a string. |
| `'\n'`, `'\t'` | A newline and a horizontal tab. |
| `'\\'`, `'\''` | A backslash and a single quote. |

**Can we change the text?** `char name[] = "tea";` makes a
writable copy. `const char *name = "tea";` points to the string
literal. Modifying a string literal has undefined behavior.

Adjacent string literals join during translation. For example,
`"green " "tea"` gives us a single string, `"green tea"`.

For a `char ch`, use `isalpha((unsigned char)ch)` from `<ctype.h>`.
The character tests accept only `EOF` or a value representable
as an `unsigned char`. Keep the `int` returned by `getchar()`
until you've checked for `EOF`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Length and capacity <sup>C89</sup>

A label has space for eight bytes. How much of that space does
the text use?

`label.c` <sup>C89</sup>

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char label[8] = "tea";

    printf("%lu\n", (unsigned long)sizeof label); /* => 8 */
    printf("%lu\n", (unsigned long)strlen(label)); /* => 3 */
    label[0] = 'T';
    puts(label); /* => Tea */
    return 0;
}
```

- `sizeof label` measures the entire array. Its capacity here is
  seven bytes of text plus one terminator.
- `strlen(label)` counts bytes before the first `'\0'`. A visible
  character can take more than one byte in a multibyte encoding.
- Both results have type `size_t`. The small values here fit in
  `unsigned long`. Use `%zu` <sup>C99</sup> to print a `size_t`
  directly.

<details>
<summary><strong>Under the hood</strong> · What if the terminator is missing?</summary>

`char code[3] = "tea";` is legal in C. The three letters fit, but
the terminator has no slot. `strlen` receives only an address, so
it has no way to stop at the end of this array. Passing `code` to
`strlen` or `puts` causes undefined behavior.

For the opposite case, `sizeof "a\0b"` is `4`. The array includes
the embedded zero and the final terminator. `strlen("a\0b")` is
just `1`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparing and copying <sup>C89</sup>

| Task | Use from `<string.h>` | Watch for |
|---|---|---|
| Compare two strings | `strcmp(a, b)` | Zero means equal. The sign gives the order. |
| Find a character | `strchr(text, 'e')` | Returns a pointer to the first match or `NULL`. |
| Find a substring | `strstr(text, "ea")` | Returns a pointer into `text` or `NULL`. |
| Copy a string | `strcpy(dst, src)` | Reserve at least `strlen(src) + 1` bytes. |
| Append a string | `strcat(dst, src)` | Reserve room for both strings and one terminator. |
| Copy bytes | `memcpy(dst, src, n)` | Copies exactly `n` bytes. Use `memmove` if the regions overlap. |

For string equality, write `strcmp(a, b) == 0`. With pointers,
`a == b` compares their addresses.

`strcpy` and `strcat` require nonoverlapping storage. `strncpy`
can leave the destination without a terminator when the source
length reaches the limit. It also pads shorter copies with zeros.

**How should a caller size a buffer?** Suppose our shop offers
`size_t shop_label(char *out, size_t capacity, const char *name);`.
We can give it a contract that lets the caller choose the storage.

| Call with the string `"tea"` | Return value | Effect |
|---|---|---|
| `shop_label(NULL, 0, "tea")` | `4` | Ask for the required bytes, including `'\0'`. |
| `shop_label(out, 3, "tea")` | `4` | Leave the buffer unchanged. |
| `shop_label(out, 4, "tea")` | `4` | Write all four bytes. |

Require a valid string and, for positive capacity, that many
writable bytes. Compute `strlen(name) + 1` before writing. If it
fits, `memmove` also handles overlap. Check each API's convention.
[`snprintf`](./23-standard-input-and-output.md#formatting-into-a-buffer-c99)
<sup>C99</sup> excludes the terminator from its return count and
can write a partial result.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Removing a line ending <sup>C89</sup>

After reading text with [`fgets`](./23-standard-input-and-output.md),
we often want to keep the words and remove the trailing newline.
`strcspn` counts the initial bytes before any character in a set.

`trim_line.c` <sup>C89</sup>

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char line[] = "green tea\r\n";
    size_t end = strcspn(line, "\r\n");

    line[end] = '\0';
    puts(line); /* => green tea */
    return 0;
}
```

Here `end` is `9`, the index of the first carriage return. The new
terminator ends the string at that point. The remaining bytes still
exist in the array. If neither character appears, the assignment
writes zero over the existing terminator.

Only do this after a successful read. For the opposite task of
building a string from several values, see
[`snprintf`](./23-standard-input-and-output.md) <sup>C99</sup>.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Pointer arithmetic](./12-pointer-arithmetic.md) · [Contents](./README.md#contents) · [14. Multidimensional arrays](./14-multidimensional-arrays.md) →
