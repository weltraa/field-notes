<a id='top'></a>

## Variables

A *variable* names a **region of memory** to **store a value**.

### Identifiers and keywords

A variable's name is an *identifier*. For the basic character set,
the following pattern describes its spelling.

```text
^[A-Za-z_][A-Za-z0-9_]*$
```

- Start with a letter or an underscore (`_`), then use any combination of
  letters, digits and underscores.
- **Identifiers** are **case-sensitive**, with a possible exception
  for external names in C89.
- At file scope, names beginning with `_` are reserved. Names beginning
  with `__` or an underscore followed by an uppercase letter are
  reserved in every scope.
- C99 also allows certain other characters through **universal character
  names**. Write `\u` followed by four hexadecimal digits or `\U` followed
  by eight. In `caf\u00E9`, the sequence `\u00E9` stands for `é`.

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

<p align='right'>(<a href='#top'>back to top</a>)</p>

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

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Initialization and assignment

The two uses of `=` in the first example serve different purposes.

- **Initialization** gives a variable its starting value. In
  `int price = 250;`, the *initializer* is `250`.
- **Assignment** stores a value in an existing variable. The statement
  `sold = 3;` is an assignment even though it's the first time we
  give `sold` a value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### `const` objects and named constants

The `const` keyword is a **type qualifier**. We can initialize an
object of type `const int` when we define it, but we can't assign
to it afterward.

**Naming constants**

<table>
  <thead>
    <tr>
      <th>Form</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>const int price = 250;</code></td>
      <td>Define a read-only object of type <code>const int</code>.</td>
    </tr>
    <tr>
      <td><code>enum { CAPACITY = 10 };</code></td>
      <td>Define a named integer constant.</td>
    </tr>
    <tr>
      <td><code>#define CAPACITY 10</code></td>
      <td>
        Define a macro that expands to <code>10</code> during preprocessing.
      </td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> In `const int price = 250;`, `250` is an **integer constant** and
> `price` names a **read-only object**. A local `const` object can get
> its value at runtime. An `enum` constant like `CAPACITY` names an
> integer value fixed at compile time.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### The `volatile` qualifier

An object declared `volatile` may change outside the normal flow of
the program. For example, a device can update its status register
between two reads.

```c
extern const volatile unsigned int status;
```

- `const` prevents us from assigning a value to `status`.
- `volatile` requires the compiler to perform each read of `status`,
  even if the program hasn't written to it.

```c
int status_changed(void) {
  unsigned int first = status;
  unsigned int second = status;

  return first != second;
}
```

`status_changed` returns `1` if the two readings differ and `0` if
they match.

> [!NOTE]
> `volatile` alone does not guarantee atomicity or thread synchronization.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Lifetimes

| Question | Concept |
|---|---|
| Where can I use this name? | **Scope** |
| Can two declarations refer to the same object or function? | **Linkage** |
| How long does the object exist? | **Storage duration** |

<p align='right'>(<a href='#top'>back to top</a>)</p>

#### Scope

<table>
  <thead>
    <tr>
      <th>Scope</th>
      <th>Where the name is available</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>File</td>
      <td>
        From its declaration to the end of the translation unit, unless hidden.
      </td>
    </tr>
    <tr>
      <td>Block</td>
      <td>
        A block groups code inside braces (<code>{ ... }</code>), as in a
        function body. A local name is visible from its declaration to the end
        of its block, unless hidden. Parameters are visible throughout the
        function body.
      </td>
    </tr>
    <tr>
      <td>Function prototype</td>
      <td>
        Parameter names last only until the end of the function declarator.
      </td>
    </tr>
    <tr>
      <td>Function</td>
      <td>
        Only labels have function scope. A <code>goto done;</code> inside a
        nested block can refer to a <code>done:</code> label elsewhere in
        the same function, even before the label appears. Another function
        can use the same label name independently.
      </td>
    </tr>
  </tbody>
</table>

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

<p align='right'>(<a href='#top'>back to top</a>)</p>

#### Linkage

A [translation unit](./02-compilation-and-linking.md#translation-units)
is the source file after preprocessing, including its headers.

<table>
  <thead>
    <tr>
      <th>Linkage</th>
      <th>Example</th>
      <th>What shares the name?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>External</td>
      <td><code>int orders = 0;</code> at file scope</td>
      <td>Other translation units can declare the same object.</td>
    </tr>
    <tr>
      <td>Internal</td>
      <td><code>static int orders;</code> at file scope</td>
      <td>Only this translation unit can refer to it by that name.</td>
    </tr>
    <tr>
      <td>None</td>
      <td><code>int orders;</code> inside a block</td>
      <td>This declaration introduces its own local object.</td>
    </tr>
  </tbody>
</table>

<p align='right'>(<a href='#top'>back to top</a>)</p>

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

At file scope, `int orders;` is a *tentative definition*. Without a
full definition in the same translation unit, it acts as `int orders = 0;`.
Putting it in `orders.h` would define `orders` in both `.c` files.

> [!NOTE]
> If `static int orders;` appears earlier at file scope and is still
> visible, `extern int orders;` preserves its **internal linkage**.

<p align='right'>(<a href='#top'>back to top</a>)</p>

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

<p align='right'>(<a href='#top'>back to top</a>)</p>

#### Storage duration

<table>
  <thead>
    <tr>
      <th>Duration</th>
      <th>Example</th>
      <th>How long does the object live?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Automatic</td>
      <td>Ordinary local <code>int count;</code></td>
      <td>From entry into its block until execution leaves the block.</td>
    </tr>
    <tr>
      <td>Static</td>
      <td>A file-scope object or a local declared <code>static</code></td>
      <td>For the whole execution of the program.</td>
    </tr>
    <tr>
      <td>Allocated</td>
      <td>An object created by <code>malloc</code></td>
      <td>
        Until deallocated, usually with
        <a href='./12-dynamic-memory-management.md#ownership-and-cleanup'>
          <code>free</code></a>.
      </td>
    </tr>
  </tbody>
</table>

<p align='right'>(<a href='#top'>back to top</a>)</p>

##### Automatic storage

Inside a block, `int count = 0;` and `auto int count = 0;` mean the
same thing. Each time we enter the block, we get a new `count`.

Without an initializer, an automatic variable has an **indeterminate value**.
Reading it before assigning a value can cause **undefined behavior**.

`return count;` gives the caller a copy of the value. Never return
`&count` because `count` ceases to exist when we leave the block.

`register` suggests faster access to a local variable or parameter
without changing its lifetime. Even if the compiler ignores the
hint, C forbids taking the address of a `register` variable with `&`.

An automatic **variable length array** <sup>C99</sup> can begin its
lifetime partway through a block. Its lifetime starts when execution
reaches its declaration and ends when execution leaves its scope.

<p align='right'>(<a href='#top'>back to top</a>)</p>

##### Static storage

A local variable declared `static` lives for the entire program and
keeps its value between calls. Its name still has block scope and
no linkage.

An `int` with static storage duration starts at `0` if we omit its
initializer.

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

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [04. Data types](./04-data-types.md) ·
[Contents](./README.md#contents) ·
[06. Expressions](./06-expressions.md) →
