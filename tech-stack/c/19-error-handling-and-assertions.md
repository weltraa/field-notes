<a id='top'></a>

## Error handling and assertions

Check for failures that can occur during normal use. Reserve **assertions**
for assumptions the program must uphold.

### Recognizing failure

Start with the function's return value. Its meaning depends on the
function. For instance, `strcmp` returns zero when its strings match.

| Call | What to check |
|---|---|
| `fopen(...)` | `NULL` means the file could not be opened. |
| `malloc(n)` | For `n > 0`, `NULL` signals failure. |
| `fgetc(stream)` | On `EOF`, check `feof(stream)` and `ferror(stream)`. |
| `fprintf(...)` | A negative result signals an output error. |
| `fclose(stream)` | `EOF` signals failure, possibly a buffered write error. |

If zero is a valid result, return a **status** and write the result
through a pointer only on success.

```c
#include <stddef.h>

int divide(unsigned a, unsigned b, unsigned *out) {
  if (b == 0 || out == NULL) {
    return 0;
  }
  *out = a / b;
  return 1;
}
```

Given `unsigned n;`, `divide(2, 3, &n)` returns `1` and stores `0` in
`n`. With a zero divisor, the function returns `0` and leaves `n`
unchanged. Check the status before reading the output. The caller
can decide whether to retry or report the error.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading `errno`

`<errno.h>` defines `errno` and error codes such as `ERANGE`. Check
`errno` only when the function documents how it reports errors.
A successful call can leave an old error in place. ISO C does not
guarantee that a failed `fopen` sets `errno`.

When [converting text to a number](./01-program-structure.md#numeric-arguments)
with `strtol`, the value `LONG_MAX` alone cannot tell us whether the
input was exactly `LONG_MAX` or too large.

1. Set `errno = 0` immediately before calling `strtol(text, &end, 10)`.
2. If `end == text`, no digits were converted. Check for unwanted
   trailing characters too.
3. Check `errno == ERANGE` for a value outside the range of `long`.
   Save `errno` in an `int` before another library call can change it.

`perror` from `<stdio.h>` writes a prefix and a description of the current
error to `stderr`. Use `strerror(saved)` from `<string.h>` to look up a
saved error code.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking assumptions

`assert(condition)` from `<assert.h>` prints a diagnostic and calls
`abort` if the condition is false. Use ordinary checks for invalid
input, allocation failures or other errors the caller can handle.

Defining `NDEBUG` before including `<assert.h>` disables assertions.
The expression inside `assert` then goes unevaluated. Keep required
work, including assignments and function calls with side effects,
outside assertions.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### A shared cleanup path

When several operations can fail, use a single exit path to release
resources in reverse order. Suppose we open a file before allocating
a buffer.

1. Initialize `file` and `buffer` to `NULL` and `status` to `EXIT_FAILURE`.
2. On each failure, use `goto cleanup;`.
3. After all operations succeed, set `status = EXIT_SUCCESS;` and
   let execution reach the label.

```c
cleanup:
  free(buffer);
  if (file != NULL && fclose(file) == EOF) {
    status = EXIT_FAILURE;
  }
  return status;
```

`free(NULL)` is safe. `fclose` requires an open stream. Checking its
result catches a final write error and preserves any earlier failure
when the close succeeds.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Leaving the program

Send results to `stdout` and diagnostics to `stderr`. To locate an
error, include `__FILE__` and `__LINE__`. Inside a function, `__func__`
<sup>C99</sup> gives its name.

Use `0` or `EXIT_SUCCESS` for success and `EXIT_FAILURE` for failure.
`<stdlib.h>` declares the termination functions and defines these macros.

- Returning from the initial call to `main` or calling `exit(status)`
  terminates the program normally. Registered `atexit` handlers run in
  reverse order. Pending output is flushed and open streams are closed.
- `_Exit(status)` <sup>C99</sup> skips the handlers. Stream cleanup is
  implementation-defined.
- `abort()` terminates the program abnormally. Pending output may be lost.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [18. Standard input and output](./18-standard-input-and-output.md) ·
[Contents](./README.md#contents) ·
[20. Undefined behavior and portability][next] →

[next]: ./20-undefined-behavior-and-portability.md
