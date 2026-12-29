<a id='top'></a>

## Variables

A *variable* names a **region of memory** to **store a value**.

### Identifiers and keywords

A variable's name is an *identifier*.

```text
^[A-Za-z_][A-Za-z0-9_]*$
```
<!-- TODO: 
  - Fourth bullet needs further explanation!
-->
- Start with a letter or an underscore (`_`), then use any combination of 
  letters, digits and underscores.
- **Identifiers** are **case-sensitive**, with a possible exception
  for external names in C89.
- **Leading underscores** have **special reservation rules**.
- C99 also allows certain other characters through **universal character
names**, as in `caf\u00E9` for `café`.

**Significant characters**

An implementation may use only the first few characters to distinguish
one identifier from another. For names using the basic character set,
the minimum number of significant characters depends on [linkage](#linkage).

| Identifier | <sup>C89</sup> | <sup>C99</sup> |
|---|---|---|
| Without external linkage | 31 | 63 |
| With external linkage | 6 | 31 |

> [!NOTE]
> C89 allows implementations to ignore case in external names and
> consider only the first six characters. For example, `basket_add`
> and `basket_get` may both be treated as `basket`.

**Keywords**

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

### Declarations and definitions

A *declaration* tells the compiler a variable's **name** and **type**.
A *definition* is a declaration that also **reserves storage** for
the variable.

```c
extern int price; /* Declaration only */
int price = 250;  /* Definition with an initializer */

int revenue(void) {
  int sold;       /* Definition without an initializer */

  sold = 3;       /* Assignment */
  return price * sold;
}
```

In C89, all declarations (including variable definitions) must come
**before the first statement** in each block. In C99, we can
mix declarations and statements **in the same block**.

**C89**

```c
int remaining(void) {
  int sold;

  sold = 3;
  {
    int left = 10 - sold;
    return left;
  }
}
```

**C99**

```c
int remaining(void) {
  int sold;

  sold = 3;
  int left = 10 - sold;
  return left;
}
```

### Initialization and assignment

The two uses of `=` in the first example serve different purposes.

- **Initialization** gives a variable its starting value. In
  `int price = 250;`, the *initializer* is `250`.
- **Assignment** stores a value in an existing variable. The statement
  `sold = 3;` is an assignment even though it's the first time we
  give `sold` a value.

### Lifetimes

| Question | Concept |
|---|---|
| Where can I use this name? | **Scope** |
| Can two declarations refer to the same object or function? | **Linkage** |
| How long does the object exist? | **Storage duration** |

#### Scope

<!-- TODO: 4th row requires better explanation! -->
| Scope | Where the name is available |
|---|---|
| File | From its declaration to the end of the translation unit, unless hidden. |
| Block | A block groups code inside braces (`{ ... }`), as in a function body. A local name is visible from its declaration to the end of its block, unless hidden. Parameters are visible throughout the function body. |
| Function prototype | Parameter names last only until the end of the function declarator. |
| Function | Only labels have this scope. A label like `done:` marks a statement. Within the same function, `goto done;` can jump to that statement even if the label appears later. |

A nested block can use variables from the surrounding block.
**What happens if both blocks declare `price`?**

```c
#include <stdio.h>

int main(void) {
  int price = 250;
  printf("%d\n", price);    /* => 250 */

  {
    int price = 180;
    printf("%d\n", price);  /* => 180 */
  }

  printf("%d\n", price);    /* => 250 */
  return 0;
}
```

The inner declaration creates a second variable. From that declaration
to the closing `}` of the nested block, the name `price` refers to the
inner variable. This is called *shadowing*. After the block ends,
`price` refers to the outer variable again. It still holds `250`.

> [!NOTE]
> With `-Wshadow`, GCC warns when a new declaration hides a name
> that was already visible. The warning points to the new declaration
> and a note shows the one it hides. C allows shadowing, but the
> warning can help you catch accidental reads or writes to the wrong
> variable.

#### Linkage

A *translation* unit is the complete piece of source code that the compiler processes as a single unit, after all preprocessing directives have been resolved.

| Linkage | Example | What shares the name? |
|---|---|---|
| External | `int orders = 0;` at file scope | Other translation units can declare the same object. |
| Internal | `static int orders;` at file scope | Only this translation unit can refer to it by that name. |
| None | `int orders;` inside a block | This declaration introduces its own local object. |

##### Sharing a variable with `extern`

To share a variable across translation units, **declare** it with
`extern` in a header and **define** it in exactly one source file.

**`orders.h`**

```c
extern int orders;
void add_order(void);
```

**`orders.c`**

```c
#include "orders.h"

int orders = 0;

void add_order(void) {
  orders = orders + 1;
}
```

**`main.c`**

```c
#include <stdio.h>
#include "orders.h"

int main(void) {
  add_order();
  printf("%d\n", orders);  /* => 1 */
  return 0;
}
```

> [!NOTE]
> If `static int orders;` appears earlier at file scope and is still
> visible, `extern int orders;` preserves its **internal linkage**.

##### Internal linkage with `static`

At file scope, `static` gives a function or variable name **internal linkage**. 
Only the current translation unit can refer to it by name.

```c
static int ticket_price(void) {
  return 250;
}

int ticket_total(int sold) {
  return ticket_price() * sold;
}
```

Another translation unit can declare and call `ticket_total`. It can
also define its own `ticket_price` without a name conflict.

#### Storage duration

| Duration | Example | How long does the object live? |
|---|---|---|
| Automatic | Ordinary local `int count;` | From entry into its block until execution leaves the block. |
| Static | A file-scope object or a local declared `static` | For the whole execution of the program. |
| Allocated | An object created by `malloc` | Until deallocated, usually with [`free`](./x-dynamic-memory-management.md). |

##### Automatic storage

Inside a block, `int count = 0;` and `auto int count = 0;` mean the
same thing. Each time we enter the block, we get a new `count`.

`return count;` gives the caller a copy of the value. Never return
`&count` because `count` ceases to exist when we leave the block.

`register` suggests faster access to a local variable or parameter
without changing its lifetime. Even if the compiler ignores the
hint, C forbids taking the address of a `register` variable with `&`.

An automatic **variable length array** <sup>C99</sup> can begin its
lifetime partway through a block. Its lifetime starts when execution
reaches its declaration and ends when execution leaves its scope.

##### Static storage

A local variable declared `static` lives for the entire program and
keeps its value between calls. Its name still has block scope and
no linkage.

```c
#include <stdio.h>

int next_ticket(void) {
  static int count;
  return ++count;
}

int main(void) {
  printf("%d\n", next_ticket());  /* => 1 */
  printf("%d\n", next_ticket());  /* => 2 */
  return 0;
}
```

C initializes `count` to `0` **once**. The first call leaves it at
`1`, so the second call increments it to `2`.

---

<!-- PRIORITY:
  - Pending #1
    **Why avoid `int orders;` in the header?** At file scope, that
    line is a *tentative definition*. If the translation unit has no
    full definition, C supplies a zero-initialized one at its end.
    Including the header in several source files could give us multiple
    definitions of the same external object.

  - Pending #2
    **How can two libraries avoid a name clash?** Keep helpers `static`
    and give related public functions a short prefix, as in
    [`bin_create` and `bin_destroy`](./22-header-files-and-modular-programming.md#an-opaque-handle-c89).
    For portable external names, make the difference visible early.
-->

<!-- TODO:
  - Explain lifetimes:
    **Does a variable start at zero?** An ordinary local variable like
    `sold` needs a value before we read it. An `int` with
    [static storage duration](./9-scope-linkage-and-storage-duration.md)
    starts at zero if we omit its initializer.

    **What if we omit the initializer?** For an `int`, the answer depends
    on its **storage duration**.

    - An ordinary local variable like `sold` has **automatic storage duration**.
      Its value is **indeterminate** until we assign to it. Reading it
      before then can lead to **undefined behavior**.
    - An `int` defined outside any function or declared `static` inside
      one has **static storage duration**. C initializes it to `0`.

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
