<a id="readme-top"></a>

## Error handling and assertions

When a file won't open or a customer enters an invalid quantity,
our program needs a way to respond. When our own calculation breaks
a rule we promised to maintain, we want to find the bug.

### Recognizing failure <sup>C89</sup>

Start with the return value. The meaning of zero depends on the
function we called.

| Call | What should we check? |
|---|---|
| `fopen(...)` | `NULL` means the stream couldn't be opened. |
| `malloc(n)` with `n > 0` | `NULL` means the allocation failed. |
| `fgetc(stream)` | `EOF` can mean end of input or a read error. Check `feof` and `ferror`. |
| `fprintf(...)` | A negative result reports an output error. |
| `fclose(stream)` | `EOF` signals an error. Buffered output may have failed while closing. |
| `strcmp(a, b)` | Zero means the strings match. |

For our own functions, we can return a status and use a pointer
for the result. That keeps a valid result of zero distinct from a
failure.

`divide_order.c` <sup>C89</sup>

```c
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>

static int share(unsigned int cups, unsigned int people,
                 unsigned int *per_person)
{
    if (people == 0 || per_person == NULL) {
        return 0;
    }

    *per_person = cups / people;
    assert(*per_person <= cups);
    return 1;
}

int main(void)
{
    unsigned int each;

    if (!share(2, 3, &each)) {
        fputs("Cannot divide the order.\n", stderr);
        return EXIT_FAILURE;
    }

    printf("%u\n", each); /* => 0 */
    return 0;
}
```

The function returns `1` for success, yet `each` holds `0`.
With zero people or a null pointer, `share` returns `0` before
dividing and leaves any supplied output untouched. Check the
status before reading `each`. Here it has no initial value.

**How do we test that promise?** Start each test with
`unsigned int each = 99;` so an accidental write is easy to spot.
Check both the return value and the output.

| Call | Status | `each` afterward |
|---|---|---|
| `share(2, 0, &each)` | `0` | `99` |
| `share(2, 1, &each)` | `1` | `2` |
| `share(2, 3, &each)` | `1` | `0` |
| `share(2, 1, NULL)` | `0` | `99` (no output supplied) |

Keeping diagnostics in `main` lets another caller retry or show
its own message. These tests need no terminal input.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading `errno` <sup>C89</sup>

`<errno.h>` defines `errno` and error codes such as `ERANGE`.
Use it when the function documents what it sets. The
[quantity parser](./25-command-line-arguments.md) follows this pattern.

1. Set `errno = 0` immediately before calling `strtol`.
2. Inspect the end pointer to see whether any digits were consumed.
3. Check for `ERANGE`. A return of `LONG_MAX` alone is ambiguous.
   The input might be exactly `LONG_MAX`.
4. If another library call must come first, save the code in an `int`.

`perror("quantity")` prints a prefix and a description of the current
`errno` to `stderr`. `strerror(saved)` from `<string.h>` looks up a
saved code. A successful call can leave an old error behind. ISO C
also makes no promise that every failed `fopen` sets `errno`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking assumptions <sup>C89</sup>

`assert` from `<assert.h>` checks an assumption while the program runs.
In `share`, no one should get more cups than we started with.
A false assertion prints a diagnostic and calls `abort`.

| If the condition fails… | Use |
|---|---|
| The caller can fix an input or retry an operation | A normal check and a status or message |
| The code has violated an internal rule | `assert(condition)` to help locate the bug |

<details>
<summary><strong>Under the hood</strong> · Why can a release build skip a function call?</summary>

If `NDEBUG` is defined when `<assert.h>` is included, the assertion
macro discards its expression. A line like `assert(share(2, 3, &each));`
would also discard the calculation. Keep required work outside
assertions. Try compiling `divide_order.c` with `-DNDEBUG`. The program
still prints `0`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A shared cleanup path <sup>C89</sup>

Suppose a function owns a file and a dynamically allocated buffer.
Several operations can fail. We can give all of them the same exit
path with [`goto`](./7-control-flow.md).

| Step | What to do |
|---|---|
| Before acquiring anything | Initialize both pointers to `NULL` and `status` to `EXIT_FAILURE`. |
| After an operation fails | Use `goto cleanup;` to skip the remaining work. |
| After the last successful operation | Set `status = EXIT_SUCCESS;` and let execution reach `cleanup:`. |
| At `cleanup:` | Release the resources in reverse order, then `return status;`. |

If we opened the file first, use `free(buffer);` and then
`if (file != NULL && fclose(file) == EOF) status = EXIT_FAILURE;`.
`free(NULL)` is safe. `fclose` needs a valid stream. This also
preserves an earlier failure if the final close succeeds.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Leaving the program <sup>C89</sup>

Send ordinary results to `stdout` and diagnostics to `stderr` so a
caller can redirect one without the other.

For a location in a diagnostic, `__FILE__` and `__LINE__` give the
source file and line number. Inside a function, `__func__`
<sup>C99</sup> gives its name. For example,
`fprintf(stderr, "%s failed\n", __func__)` names the current function.

| Action | Effect |
|---|---|
| `return 0;` or `return EXIT_SUCCESS;` in `main` | Normal termination with a success status. |
| `return EXIT_FAILURE;` in `main` | Normal termination with a failure status. |
| `exit(status)` | Terminate normally from another function. Run `atexit` handlers in reverse registration order and flush open output streams. |
| `_Exit(status)` <sup>C99</sup> | Terminate without running `atexit` handlers. Stream cleanup is implementation-defined. |
| `abort()` | Abnormal termination. Don't rely on pending output being written. |

Release resources where their owner can check for errors. In
particular, closing a [file](./24-files-and-streams.md) explicitly
lets us report a final write failure before returning success.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [25. Command-line arguments](./25-command-line-arguments.md) · [Contents](./README.md#contents) · [27. Standard library](./27-standard-library.md) →
