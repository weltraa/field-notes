<!-- TODO:

  Explain:
    - Initialization
    - Declaration without initialization (garbage value?)
    - Assignment (operators += not yet.)

-->

<a id='top'></a>

## Variables

A *variable* names a **region of memory** to **store a value**. A variable's 
name is an *identifier*. 

```text
^[A-Za-z_][A-Za-z0-9_]*$
```
<!-- TODO: 
  - Fourth bullet needs further explanation!
-->
- Start with a letter or an underscore (`_`), then use any combination of 
  letters, digits and underscores.
- **Identifiers** are **case-sensitive**.
- **Leading underscores** have **special reservation rules**.
- C99 also allows certain other characters through **universal character
names**, as in `caf\u00E9` for `café`.

We can't use any of these **keywords** as variable names.

| A–D | E–L | R–S | T–W and `_` |
|---|---|---|---|
| `auto` | `else` | `register` | `typedef` |
| `break` | `enum` | `restrict` <sup>C99</sup> | `union` |
| `case` | `extern` | `return` | `unsigned` |
| `char` | `float` | `short` | `void` |
| `const` | `for` | `signed` | `volatile` |
| `continue` | `goto` | `sizeof` | `while` |
| `default` | `if` | `static` | `_Bool` <sup>C99</sup> |
| `do` | `inline` <sup>C99</sup> | `struct` | `_Complex` <sup>C99</sup> |
| `double` | `int` | `switch` | `_Imaginary` <sup>C99</sup> |
| | `long` | | |

### Declarations

<!-- TODO: Explain difference?
  -  A definition of a variable also provides storage for it.
-->

A *declaration* tells the compiler about the **name** and its **type**.

<!-- TODO: add code snippets? -->
In C89, put declarations at the beginning of each block. We can open a nested
block with braces if we need a new local variable after a statement.
In C99, we can declare it where we first need it.

---


<!-- TODO:
  - Explain lifetimes:
    **Does a variable start at zero?** An ordinary local variable like
    `sold` needs a value before we read it. An `int` with
    [static storage duration](./9-scope-linkage-and-storage-duration.md)
    starts at zero if we omit its initializer.


  - Explain constants (not literals):
    ### Naming a constant <sup>C89</sup>

    | Form | When to use it |
    |---|---|
    | `const int price = 250;` | Give an object a type and prevent assignments through this name. |
    | `enum { CAPACITY = 10 };` | Name an integer constant usable in a `case` label or fixed array bound. |
    | `#define CAPACITY 10` | Supply tokens for the [preprocessor](./21-preprocessor-and-macros.md), including `#if` tests. |

    For an object defined with `const`, attempting to modify it through
    a cast has undefined behavior. A pointer to `const` can also provide
    a read-only view of an object that other code may change.


  - `volatile` keyword: 
    **What about `volatile`?** A value can change outside the normal
    flow of the program, as with a hardware status register. With
    `const volatile unsigned int status`, the program can read the
    value but can't assign to it through `status`. The implementation
    must respect volatile accesses even if the same read appears twice.
    `volatile` alone doesn't make an update atomic.

  - Relocate?
    <details>
    <summary><strong>Under the hood</strong> · Why can't we use <code>price</code> in a <code>case</code> label?</summary>

    A case label needs an **integer constant expression**. An `enum`
    constant qualifies. Reading an object like `price` does not, even
    if the compiler knows its value. The same distinction applies to
    `int cups[price];` inside a function. C89 needs a constant bound
    here. A [variable length array](./10-arrays.md) <sup>C99</sup>
    can use the local `price` as its bound when the value is positive.

    </details>
-->
