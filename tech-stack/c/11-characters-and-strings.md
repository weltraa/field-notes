<a id='top'></a>

## Characters and strings

A **string** is a sequence of characters up to and including the first
null character, `'\0'`. A `char` array needs that terminator to be used
as a string.

### Characters and literals

| Expression | Meaning |
|---|---|
| `'A'` | A character constant of type `int` |
| `"A"` | An array containing `'A'` and `'\0'` |
| `'0'` | The printable digit zero |
| `'\0'` | The character with value zero |
| `'\n'`, `'\t'` | Newline and horizontal tab |
| `'\\'`, `'\''` | Backslash and single quote |

`char text[] = "abc";` creates a writable copy. With
`const char *text = "abc";`, the pointer refers to the literal.
Modifying a string literal has undefined behavior.

Adjacent literals join during translation. `"ab" "cd"` forms `"abcd"`.
In `ready ? "yes" : "no"`, the result points to the first character
of the selected literal.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Testing characters

The functions in `<ctype.h>` accept `EOF` or a value representable as
an `unsigned char`. For a plain `char ch`, use `isalpha((unsigned char)ch)`.
Keep the `int` returned by
[`getchar`](./18-standard-input-and-output.md#reading-characters-and-lines)
until you have checked for `EOF`.

The digits `'0'` through `'9'` have consecutive values in C's execution
character set. Once `ch >= '0' && ch <= '9'` holds, `ch - '0'` gives
the digit's numeric value. Letters have no such guarantee.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Length and capacity

For `char text[8] = "abc";`, `sizeof text` gives the array's capacity
in bytes, while `strlen(text)` counts the bytes before the first
`'\0'`. Both results have type `size_t`. A character can occupy several
bytes in a multibyte encoding.

| Declaration | `sizeof text` | `strlen(text)` |
|---|---|---|
| `char text[8] = "abc";` | `8` | `3` |
| `char text[] = "a\0b";` | `4` | `1` |
| `char text[3] = "abc";` | `3` | Undefined behavior |

The last declaration is valid, but leaves no room for a terminator.
Passing that array to `strlen` or `puts` can read past its end. Once
an array converts to a pointer, `sizeof` on the pointer measures only
the pointer itself.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparing and copying

Include `<string.h>`. Use `strcmp(a, b) == 0` to compare contents.
With pointers, `a == b` compares addresses.

| Call | Result or requirement |
|---|---|
| `strcmp(a, b)` | Negative, zero or positive for less, equal or greater |
| `strchr(s, ch)` | Pointer to the first matching character or `NULL` |
| `strstr(s, sub)` | Pointer to the first matching substring or `NULL` |
| `strcpy(dst, src)` | Reserve at least `strlen(src) + 1` bytes. |
| `strcat(dst, src)` | Allow for both strings and one terminator. |
| `memcpy(dst, src, n)` | Copy `n` bytes between nonoverlapping regions. |
| `memmove(dst, src, n)` | Copy `n` bytes even when the regions overlap. |

`strcpy` and `strcat` require nonoverlapping storage. `strncpy` pads
short copies with zeros and can omit the terminator if the source
length reaches the limit.

For an all-or-nothing copy, check the required size before writing.

```c
size_t needed = strlen(src) + 1;
if (needed <= capacity) {
  memmove(dst, src, needed);
}
```

Document whether a size includes the terminator and what happens
when the buffer is too small. For example,
[`snprintf`](./18-standard-input-and-output.md#formatting-into-a-buffer)
<sup>C99</sup> excludes the terminator from its return count and
can write a partial result.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Removing a line ending

After a successful `fgets`, use `strcspn` to find the first carriage
return or newline and replace it with the terminator.

```c
line[strcspn(line, "\r\n")] = '\0';
```

If neither character occurs, `strcspn` returns the length of the
string. The assignment then overwrites the existing terminator.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [10. Pointers](./10-pointers.md) ·
[Contents](./README.md#contents) ·
[12. Dynamic memory management](./12-dynamic-memory-management.md) →
