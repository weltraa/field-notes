<a id="readme-top"></a>

## Scope, linkage and storage duration

A counter can remember earlier calls even when only one function
knows its name. Three separate rules explain how.

| Question | Concept |
|---|---|
| Where can I use this name? | **Scope** |
| Can two declarations refer to the same object or function? | **Linkage** |
| How long does the object exist? | **Storage duration** |

### Scope and shadowing <sup>C89</sup>

A local name can hide another name in an enclosing scope. This is
called **shadowing**. The outer object keeps its value.

`names.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int price = 250;

    {
        int price = 180;
        printf("%d\n", price);  /* => 180 */
    }

    printf("%d\n", price);      /* => 250 */
    return 0;
}
```

| Scope | Where the name is available |
|---|---|
| File | From its declaration to the end of the translation unit, unless hidden. |
| Block | Within the enclosing block. Parameters of a function definition also have block scope. |
| Function prototype | Parameter names last only until the end of the function declarator. |
| Function | A label for `goto` is visible throughout its function, even before the label. |

A local variable's name becomes visible just after its declarator,
**before** its initializer. In the example, `int price = price;`
inside the inner block would try to read the new variable's own
indeterminate value. Choose different names when you need both.
Try `gcc -std=c89 -Wshadow -fsyntax-only names.c` to see where
the inner declaration hides the outer one.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Linkage across files <sup>C89</sup>

A *translation unit* is the source that results from preprocessing
one source file, including the headers it brings in.

| Linkage | Example | What shares the name? |
|---|---|---|
| External | `int orders = 0;` at file scope | Other translation units can declare the same object. |
| Internal | `static int orders;` at file scope | Only this translation unit can refer to it by that name. |
| None | `int orders;` inside a block | This declaration introduces its own local object. |

To share a counter, put `extern int orders;` in a
[header](./22-header-files-and-modular-programming.md) and exactly
one definition, such as `int orders = 0;`, in a source file.
A visible earlier declaration can give an `extern` declaration
internal linkage.

**Why avoid `int orders;` in the header?** At file scope, that
line is a *tentative definition*. If the translation unit has no
full definition, C supplies a zero-initialized one at its end.
Including the header in several source files could give us multiple
definitions of the same external object.

**How can two libraries avoid a name clash?** Keep helpers `static`
and give related public functions a short prefix, as in
[`bin_create` and `bin_destroy`](./22-header-files-and-modular-programming.md#an-opaque-handle-c89).
For portable external names, make the difference visible early.

- <sup>C89</sup> An implementation may use just the first
  six characters and ignore case. `basket_add` and `basket_get`
  can both look like `basket`.
- <sup>C99</sup> At least 31 initial characters of ordinary
  external identifiers are significant, and case matters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Storage duration <sup>C89</sup>

| Duration | Example | How long does the object live? |
|---|---|---|
| Automatic | Ordinary local `int count;` | From entry into its block until execution leaves the block. |
| Static | A file-scope object or a local declared `static` | For the whole execution of the program. |
| Allocated | An object created by `malloc` | Until deallocated, usually with [`free`](./18-dynamic-memory-management.md). |

An automatic [variable length array](./10-arrays.md) <sup>C99</sup>
starts its lifetime when execution reaches its declaration. It
lasts until execution leaves the scope of that declaration.

Never return the address of an ordinary automatic local variable.
Once the call ends, that object is gone. Returning a copy of its
value, as in `return count;`, is fine.

The keyword `auto` makes the usual local storage duration explicit.
`register` suggests fast access for a local variable or parameter.
The compiler can ignore the suggestion, but C still forbids applying
`&` to a variable declared `register`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Two uses of `static` <sup>C89</sup>

Suppose only the code that prints tickets needs to know the next
number. A local `static` keeps the count between calls.

`next_ticket.c` <sup>C89</sup>

```c
#include <stdio.h>

static int next_ticket(void)
{
    static int count;
    return ++count;
}

int main(void)
{
    printf("%d\n", next_ticket());  /* => 1 */
    printf("%d\n", next_ticket());  /* => 2 */
    return 0;
}
```

- On `next_ticket`, `static` gives the function name internal linkage.
- On `count`, `static` gives the object static storage duration.
  Its name still has block scope and no linkage.

<details>
<summary><strong>Under the hood</strong> · Why doesn't the second call start at zero?</summary>

C initializes objects with static storage duration once, before
program startup. Here `count` starts at zero because it has no
explicit initializer. Entering the function again takes us back
to the same object. An ordinary `int count = 0;` would run its
initializer each time, so both calls would return `1`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Functions and prototypes](./8-functions-and-prototypes.md) · [Contents](./README.md#contents) · [10. Arrays](./10-arrays.md) →
