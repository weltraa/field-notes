<a id='top'></a>

## Standard input and output

Include `<stdio.h>` to work with **streams**. A hosted program
starts with three standard streams. The shell can connect each
of them to a terminal, a file or another program.

| Stream | Typical use | Example |
|---|---|---|
| `stdin` | Read input | `getchar()` |
| `stdout` | Write output | `puts("Ready")` |
| `stderr` | Report errors | `fputs("Error\n", stderr)` |

### Printing values

`printf` writes formatted text to `stdout`. Each conversion expects
an argument of the right type, except `%%`, which prints a literal `%`.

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

- `%03d` pads with zeros to a **minimum width** of three.
  A four-digit number still prints all four digits.
- `%.2f` prints two digits after the decimal point.
- `printf` returns the number of characters printed, or a
  negative value on error. `puts` adds a newline automatically.
- For text supplied by a user, use `printf("%s", text)` or
  `fputs(text, stdout)`. Keep control of the format string.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading characters and lines

`getchar()` reads one character from `stdin`. It returns an
`unsigned char` converted to `int`, or the negative value `EOF` on
end-of-file or a read error. Store the result in an `int` and check
for `EOF` first. Converting it to `char` too soon can make `EOF`
indistinguishable from a valid character.

To read a line into a `char` array named `line`, call
`fgets(line, sizeof line, stdin)`.

- On success, `fgets` returns `line`. It reads at most `sizeof line - 1`
  characters and appends `'\0'`.
- `fgets` keeps the newline if it reads one. Without it, the line may
  continue beyond the buffer or end at EOF without a newline. For long
  lines, read the rest or reject the line.
- `NULL` signals a read error or end-of-file before any characters
  were read. Use `ferror(stdin)` to check for a read error.

Avoid `gets`. It has no way to limit how much it writes to the array.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Scanning fields

`scanf` reads from `stdin`. `sscanf` uses the same format rules on a
string, so we can read a line with `fgets` and parse it separately.
Both functions need a pointer to each destination.

| Destination | Conversion | Argument |
|---|---|---|
| `int n;` | `%d` | `&n` |
| `float x;` | `%f` | `&x` |
| `double y;` | `%lf` | `&y` |
| `char word[8];` | `%7s` | `word` |
| `char ch;` | `%c` | `&ch` |

- `%s` reads a word. Limit the field width to the array's capacity
  minus one to leave room for `'\0'`. The array name converts to a
  pointer to its first character.
- `%c` reads one character, including whitespace, without adding
  `'\0'`. Use `" %c"` to skip leading whitespace.

Check that the return value matches the expected **number of assignments**.
Both functions return `EOF` if input fails before the first conversion.
A failed match with `scanf` can leave unread input in `stdin`.

If a numeric result cannot fit in its destination, the behavior is
undefined. For integers of unknown range, read text, convert it with
[`strtol`](./19-error-handling-and-assertions.md#reading-errno) from
`<stdlib.h>` and check the range before assigning.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Formatting into a buffer

`sprintf` writes formatted text to a character array. It takes no size
argument, so use it only when the entire string, including `'\0'`, fits.

`snprintf` <sup>C99</sup> takes the buffer capacity **including** room
for `'\0'`. It returns the number of characters the full result would
need **excluding** that terminator.

- A negative result signals an encoding error.
- A result equal to or greater than the capacity means the full
  string did not fit.

```c
char buffer[16];
int n = snprintf(buffer, sizeof buffer, "%d", 42);

if (n >= 0 && (size_t)n < sizeof buffer) {
  puts(buffer);
}
```

To measure the output without writing it, pass `NULL` and a capacity
of zero to `snprintf`. Before allocating, check that the result is
nonnegative and that the count plus one fits in `size_t`. Check the
second call too. A large enough fixed buffer saves a formatting pass.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Opening and closing files

`fopen` connects a file to a stream. It returns a `FILE *` on success
or `NULL` on failure. The stream tracks its position, buffered data,
end-of-file indicator and error indicator.

| Mode | Access | Existing file | Missing file |
|---|---|---|---|
| `"r"` | Read | Keep contents | Fail |
| `"w"` | Write | **Erase contents** | Create |
| `"a"` | Append | Write at the end | Create |
| `"r+"` | Read and write | Keep contents | Fail |
| `"w+"` | Read and write | **Erase contents** | Create |
| `"a+"` | Read and append | Always write at the end | Create |

Text streams may translate line endings. Add `b` for binary data,
as in `"rb"` or `"wb+"`. `tmpfile()` opens a temporary binary update
stream. Its file is removed on close or normal program termination.

Call `fclose(file)` once. It returns `EOF` on failure. Buffered output
may first report a write error during `fflush` or `fclose`. The stream
is unusable after closing, even if the call failed.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Switching between reading and writing

On an **update stream** (a mode with `+`), the operation that comes
first determines how to change direction.

- **Write, then read.** Call `fflush(file)` or reposition the stream.
- **Read, then write.** Reposition the stream unless the read
  encountered end of file.

Use `fflush(stdout)` to display a prompt before waiting for input.
Using `fflush(stdin)` to discard input has no portable meaning.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking reads and writes

Test the read itself. `feof` reports an earlier attempt to read past
the end and cannot predict whether the next read will succeed.

```c
char line[128];
while (fgets(line, sizeof line, file) != NULL) {
  fputs(line, stdout);
}
if (ferror(file)) {
  fputs("Read error\n", stderr);
}
```

- `fgetc(file)` returns an `int`. Check for `EOF` before converting it.
- `fread` and `fwrite` report the number of **complete elements**
  transferred. Use an element size of `1` to count bytes. Process
  only the bytes read. A short write signals an error.
- `ferror(file)` and `feof(file)` test the error and end-of-file
  indicators. `clearerr(file)` clears both before a retry.

For portable binary files, specify the encoding and byte order of
each field. Writing a whole [structure](./13-structures.md#layout-and-padding)
can include padding and machine-specific representations.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Stream positions

| Call | Effect |
|---|---|
| `ftell(file)` | Return a `long` position or `-1L` on failure. |
| `fseek(file, offset, origin)` | Move to a position. Zero means success. |
| `rewind(file)` | Return to the start and clear the error indicator. |
| `fgetpos(file, &pos)` | Save the position in an `fpos_t` object. |
| `fsetpos(file, &pos)` | Restore a saved position. |

`SEEK_SET`, `SEEK_CUR` and `SEEK_END` measure from the start, current
position and end. A successful seek clears the end-of-file indicator.
Some streams cannot seek. `rewind` has no return value.

For a text stream, use a zero offset or restore a successful `ftell`
result with `SEEK_SET`. The difference between text positions need
not equal the number of characters between them.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [17. Standard library](./17-standard-library.md) ·
[Contents](./README.md#contents) ·
[19. Error handling and assertions](./19-error-handling-and-assertions.md) →
