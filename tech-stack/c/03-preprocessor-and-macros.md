<a id='top'></a>

## Preprocessor and macros

The **preprocessor** handles directives before the compiler checks C
types. `#include` brings in a
[header](./02-compilation-and-linking.md#headers-and-source-files).
`#define` defines a **macro** that replaces a name with a sequence of tokens.

### Defining macros

An **object-like macro** expands wherever its name appears in ordinary
code. A **function-like macro** takes arguments.

```c
#define WIDTH 4
#define SQUARE(x) ((x) * (x))
```

`SQUARE(WIDTH + 1)` expands to `((4 + 1) * (4 + 1))`.

- In a function-like definition, put `(` immediately after the name.
  A space there would define an object-like macro.
- Parenthesize each use of an expression parameter and the entire
  expression. Leave the final semicolon to the caller.
- A backslash immediately before a newline continues the directive
  on the next line. `#undef WIDTH` removes the definition of `WIDTH`.

Each use of a parameter can evaluate the argument again. `SQUARE(i++)`
expands to `((i++) * (i++))`, which modifies `i` twice without a sequence
point and has **undefined behavior**. Use a
[function](./08-functions.md#arguments-and-return-values) when an
argument must be evaluated only once.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Conditional compilation

`#if` selects which code reaches the compiler. An ordinary `if` chooses
which statements to execute at runtime.

| Directive | Purpose |
|---|---|
| `#ifdef TRACE` | Include code if `TRACE` is defined, even as `0`. |
| `#ifndef TRACE` | Include code if `TRACE` is undefined. |
| `#if TRACE` | Include code if the expanded expression is nonzero. |
| `#elif`, `#else`, `#endif` | Test again, fall back or end the group. |
| `#error message` | Require a diagnostic during translation. |
| `#pragma` | Request special handling by the implementation. |

Use `defined(NAME)` to test for a macro in a `#if` expression. After
macro expansion and `defined` checks, remaining identifiers count as zero.
The preprocessor has no access to variables, enum values or `sizeof`.

`__STDC__` alone cannot distinguish C89 from C99. C89 does not require
`__STDC_VERSION__`. C99 defines it as `199901L`.

```c
#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 199901L
  /* C99 or later */
#else
  /* C89 fallback */
#endif
```

`_Pragma` <sup>C99</sup> lets a macro expansion request a pragma.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Stringizing and token pasting

In a macro replacement, `#` turns a parameter's spelling into a string
literal. `##` joins two tokens to form one valid preprocessing token.

| Definition | Use | Expansion |
|---|---|---|
| `#define TEXT(x) #x` | `TEXT(WIDTH)` | `"WIDTH"` |
| `#define JOIN(a, b) a ## b` | `JOIN(max, _size)` | `max_size` |

Parameters next to `#` or `##` use the original argument tokens. To
expand a macro first, add a second layer. With `#define STR(x) TEXT(x)`
and `#define WIDTH 4`, `STR(WIDTH)` expands to `"4"`.

For diagnostics, `__FILE__` gives the current source filename and
`__LINE__` gives the line number.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Variadic macros <sup>C99</sup>

Use `...` to accept a variable number of arguments and `__VA_ARGS__`
to insert their tokens into the replacement.

```c
#include <stdio.h>

#define NOTE(...) fprintf(stderr, "Note: " __VA_ARGS__)
```

The first argument must be a string literal so it can join the
`"Note: "` prefix. Both `NOTE("ready\n")` and `NOTE("%d\n", 3)` supply
a format. For runtime text, use `NOTE("%s\n", message)`.

The macro forwards tokens during preprocessing. The
[variadic function](./08-functions.md#variadic-functions) `fprintf`
reads the argument values at runtime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [02. Compilation and linking](./02-compilation-and-linking.md) ·
[Contents](./README.md#contents) ·
[04. Data types](./04-data-types.md) →
