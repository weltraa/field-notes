<a id="readme-top"></a>

## Files and streams

`fopen` connects a file to a stream and returns a `FILE *`.
The stream keeps track of the current position, any buffered
data and whether an operation encountered an error or end of file.
Include `<stdio.h>`.

### Choosing a mode <sup>C89</sup>

For `FILE *file = fopen("orders.txt", "r");`, check
`file == NULL` before trying to read anything.

| Mode | Purpose | If the file exists | If missing |
|---|---|---|---|
| `"r"` | Read | Start at the beginning | Fail |
| `"w"` | Write | **Erase the contents** | Create |
| `"a"` | Append | Write at the end | Create |
| `"r+"` | Read and write | Keep the contents | Fail |
| `"w+"` | Read and write | **Erase the contents** | Create |
| `"a+"` | Read and append | Keep the contents and always write at the end | Create |

Add `b` for binary data, as in `"rb"` or `"wb+"`. In text mode,
the library can translate line endings between the file's format
and `'\n'`. Binary mode lets us work with the stored bytes.

Use `fclose(file)` once when done. Check for `EOF` on failure,
especially after writing. Even if closing fails, the stream
can no longer be used.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing and reading the same file <sup>C89</sup>

`tmpfile()` creates a temporary binary stream for reading and
writing. The file is removed when we close it or the program
terminates normally. This lets us try a round trip without
overwriting an existing file.

`round_trip.c` <sup>C89</sup>

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    FILE *file = tmpfile();
    char line[32];

    if (file == NULL) {
        return EXIT_FAILURE;
    }

    if (fputs("tea\n", file) == EOF ||
        fseek(file, 0L, SEEK_SET) != 0 ||
        fgets(line, sizeof line, file) == NULL) {
        fclose(file);
        return EXIT_FAILURE;
    }
    if (fclose(file) == EOF) {
        return EXIT_FAILURE;
    }

    fputs(line, stdout); /* => tea */
    return 0;
}
```

`fputs` writes the characters we supply. `fseek` moves back to
the beginning. `fgets` keeps the newline, so we print the result
with `fputs` to avoid adding another one.

| Switching directions on an update stream | Action in between |
|---|---|
| Write, then read | Call `fflush` or reposition the stream. |
| Read, then write | Reposition the stream unless the read encountered end of file. |

<details>
<summary><strong>Under the hood</strong> · Why can a write succeed and closing the file fail?</summary>

A stream may collect output in memory before sending it to the
host system. A later `fflush` or `fclose` can be the first time
we learn the disk is full. To show a prompt before waiting for
input, flush `stdout`. Using `fflush(stdin)` to discard input
has no portable meaning in C89 or C99.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Recognizing the end of input <sup>C89</sup>

**Read first, then check the result.** A loop like
`while (fgets(line, sizeof line, file) != NULL)` only processes
successful reads. A loop using `while (!feof(file))` can process
old data once more or keep going after a read error.

| Operation | What to check |
|---|---|
| `fgetc(file)` | Store the result in an `int` and check for `EOF`. |
| `fread(data, 1, capacity, file)` | Returns the number of bytes read. Process only those bytes. |
| `fwrite(data, 1, count, file)` | A result below `count` signals a write error. |
| `ferror(file)` | Nonzero if an error was recorded. |
| `feof(file)` | Nonzero if a read encountered end of file. |
| `clearerr(file)` | Clear both indicators before retrying after recovery. |

`fread` and `fwrite` count **complete elements**. An element
size of 1 makes the return value a byte count. Dumping a whole
structure can include padding and machine-specific byte order.
For shared files, define how to encode each field.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Saving and restoring a position <sup>C89</sup>

| Call | Effect |
|---|---|
| `ftell(file)` | Return the current position as a `long`, or `-1L` on failure. |
| `fseek(file, offset, origin)` | Reposition the stream. On success it returns 0 and clears the end-of-file indicator. |
| `rewind(file)` | Return to the start and clear the error indicator. No return value. |
| `fgetpos(file, &pos)`, `fsetpos(file, &pos)` | Save and restore a position using an `fpos_t` object. |

`SEEK_SET` measures from the start, `SEEK_CUR` from the current
position and `SEEK_END` from the end. Some streams cannot seek.

For a text stream, use a zero offset or restore a successful
`ftell` result with `SEEK_SET`. A text position can include
information about line endings, so subtracting positions need
not give the number of characters between them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [23. Standard input and output](./23-standard-input-and-output.md) · [Contents](./README.md#contents) · [25. Command-line arguments](./25-command-line-arguments.md) →
