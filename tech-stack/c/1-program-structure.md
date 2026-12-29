<a id="readme-top"></a>

## Program structure

A C program can fit in a single text file. We'll start with a small
receipt and follow the value of an order from the first declaration
to the line printed on the screen.

### A first program <sup>C89</sup>

Save this as `receipt.c`. We'll use a **hosted** environment, where
the standard library is available and execution starts in `main`.

`receipt.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int price = 250;
    int cups = 3;
    int total = price * cups;

    printf("Total in cents: %d\n", total); /* => Total in cents: 750 */
    return 0;
}
```

With GCC and a shell, build the file and run the resulting program.

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra receipt.c -o receipt
./receipt
```

| Part | What does it tell us? |
|---|---|
| `#include <stdio.h>` | Make the declarations for standard input and output available. |
| `int main(void)` | Define the entry function. It takes no arguments and returns an integer. |
| `{` and `}` | Group declarations and statements into a block. |
| `int price = 250;` | Create an integer named `price` with an initial value. |
| `printf(...)` | Print the total. `%d` takes an `int` and `\n` ends the line. |
| `return 0;` | Report success to the environment that started the program. |

The number on the receipt and the exit status have different readers.
The customer sees `750`. The shell gets the success status.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a source file <sup>C89</sup>

- **Identifiers** name things such as variables and functions.
  `price` and `Price` are different names. A name can contain
  digits, but it can't start with one.
- **Keywords** such as `int` and `return` have meanings built into
  the language. We can't use them as variable names.
- **Expressions** compute values or have effects. `price * cups`
  computes a value. The call to `printf` writes output.
- **Statements** tell the program what to do. A semicolon completes
  a call used as a statement. A preprocessing directive such as
  `#include` normally ends at the newline.

Use `/* ... */` for a comment that can span several lines. These
comments don't nest. The `/* => ... */` comments in the guide show
expected output.

<details>
<summary><strong>Under the hood</strong> · Who calls <code>main</code>?</summary>

On a typical desktop system the executable contains startup code
supplied by the implementation. It prepares the environment, calls
`main` and handles the result. Returning from the initial call to
`main` performs normal termination, including flushing buffered
output. A freestanding environment, such as a microcontroller,
can use a different startup procedure.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading older programs <sup>C99</sup>

Older ANSI C examples often start with `main()`. Here's how to read
them and how to write code that works in both editions.

| Question | <sup>C89</sup> | <sup>C99</sup> |
|---|---|---|
| Can a function definition omit its return type? | It defaults to `int`. | A type is required. |
| Where do declarations go inside a block? | Before its statements. | We can also declare a variable after a statement. |
| Can `//` start a line comment? | No. Use `/* ... */`. | Yes, up to the end of the line. |
| What if execution reaches the closing brace of `main`? | Write an explicit `return` for a reliable status. | For `int main`, this returns zero. |

For both versions, use `int main(void)` and an explicit `return 0;`.
When the program needs arguments, use the
[two-parameter form](./25-command-line-arguments.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Compilation and linking](./2-compilation-and-linking.md) →
