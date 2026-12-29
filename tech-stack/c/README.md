# C quick reference

Start with [a short program](./1-program-structure.md) or look up a
specific operation below. This guide covers **ANSI C89** and **C99**
in a hosted environment with the standard C library.

- <sup>C89</sup> means the feature was already available in C89.
  The examples with this mark also work in C99.
- <sup>C99</sup> marks a feature or rule that differs from the
  original C89 baseline. The index highlights sections devoted to
  these differences. Smaller changes are marked next to the relevant
  type, operator or library function.
- When the same expression has different results in the two editions,
  look for a side-by-side comparison, as in
  [division with negative operands](./5-operators-and-expressions.md#arithmetic-and-remainders-c89).

[Contents](#contents) · [Run the examples](#trying-the-examples) · [API design](#api-design)

## Contents

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [First program](./1-program-structure.md#a-first-program-c89) · [Source files](./1-program-structure.md#reading-a-source-file-c89) · [Older code](./1-program-structure.md#reading-older-programs-c99) <sup>C99</sup> |
| 2. [Compilation and linking](./2-compilation-and-linking.md) | [Build options](./2-compilation-and-linking.md#building-a-program-c89) · [Translation steps](./2-compilation-and-linking.md#following-one-file-c89) · [Diagnostics](./2-compilation-and-linking.md#finding-a-build-error-c89) · [Compatibility](./2-compilation-and-linking.md#changing-a-library-c89) |
| 3. [Data types and limits](./3-data-types-and-limits.md) | [Integer ranges](./3-data-types-and-limits.md#integer-types-c89) · [`sizeof`](./3-data-types-and-limits.md#bytes-and-sizeof-c89) · [Floating point](./3-data-types-and-limits.md#floating-point-types-c89) · [`bool` and widths](./3-data-types-and-limits.md#booleans-integer-widths-and-complex-numbers-c99) <sup>C99</sup> |
| 4. [Variables and constants](./4-variables-and-constants.md) | [Initialization](./4-variables-and-constants.md#declaring-and-initializing-variables-c89) · [Literals](./4-variables-and-constants.md#writing-values-directly-c89) · [`const` and `volatile`](./4-variables-and-constants.md#naming-a-constant-c89) · [Mixed declarations](./4-variables-and-constants.md#declarations-after-statements-c99) <sup>C99</sup> |
| 5. [Operators and expressions](./5-operators-and-expressions.md) | [Division](./5-operators-and-expressions.md#arithmetic-and-remainders-c89) · [Short-circuiting](./5-operators-and-expressions.md#comparisons-and-short-circuiting-c89) · [`++` and `--`](./5-operators-and-expressions.md#assignment-and-increments-c89) · [Precedence](./5-operators-and-expressions.md#precedence-and-associativity-c89) |
| 6. [Type conversions and casting](./6-type-conversions-and-casting.md) | [Casts](./6-type-conversions-and-casting.md#choosing-where-to-cast-c89) · [Promotions](./6-type-conversions-and-casting.md#integer-promotions-c89) · [Usual conversions](./6-type-conversions-and-casting.md#finding-a-common-type-c89) · [Narrowing](./6-type-conversions-and-casting.md#conversions-that-can-lose-information-c89) |
| 7. [Control flow](./7-control-flow.md) | [`if`](./7-control-flow.md#choosing-a-branch-c89) · [`switch`](./7-control-flow.md#selecting-a-case-c89) · [Loops](./7-control-flow.md#choosing-a-loop-c89) · [`for` declarations](./7-control-flow.md#loop-local-declarations-c99) <sup>C99</sup> · [Early exits](./7-control-flow.md#leaving-a-block-c89) |
| 8. [Functions and prototypes](./8-functions-and-prototypes.md) | [Prototypes](./8-functions-and-prototypes.md#reading-a-prototype-c89) · [Parameters](./8-functions-and-prototypes.md#arguments-and-return-values-c89) · [`f()` vs. `f(void)`](./8-functions-and-prototypes.md#empty-parameter-lists-and-older-code-c89) · [Recursion](./8-functions-and-prototypes.md#recursion-c89) |
| 9. [Scope, linkage and storage duration](./9-scope-linkage-and-storage-duration.md) | [Scope](./9-scope-linkage-and-storage-duration.md#scope-and-shadowing-c89) · [Linkage](./9-scope-linkage-and-storage-duration.md#linkage-across-files-c89) · [Lifetime](./9-scope-linkage-and-storage-duration.md#storage-duration-c89) · [`static`](./9-scope-linkage-and-storage-duration.md#two-uses-of-static-c89) |
| 10. [Arrays](./10-arrays.md) | [Bounds](./10-arrays.md#declaring-an-array-c89) · [Element count](./10-arrays.md#counting-and-passing-elements-c89) · [Designators](./10-arrays.md#designated-initializers-c99) <sup>C99</sup> · [VLAs](./10-arrays.md#variable-length-arrays-c99) <sup>C99</sup> |
| 11. [Pointers](./11-pointers.md) | [`&` and `*`](./11-pointers.md#addresses-and-values-c89) · [Null pointers](./11-pointers.md#when-can-we-follow-a-pointer-c89) · [`const`](./11-pointers.md#reading-pointer-types-c89) · [`restrict`](./11-pointers.md#the-restrict-qualifier-c99) <sup>C99</sup> |
| 12. [Pointer arithmetic](./12-pointer-arithmetic.md) | [Offsets](./12-pointer-arithmetic.md#moving-through-an-array-c89) · [One past the end](./12-pointer-arithmetic.md#stopping-one-past-the-end-c89) · [Subtraction](./12-pointer-arithmetic.md#distances-and-comparisons-c89) · [`*p++`](./12-pointer-arithmetic.md#moving-the-pointer-or-changing-a-value-c89) |
| 13. [Characters and strings](./13-characters-and-strings.md) | [Literals](./13-characters-and-strings.md#characters-and-literals-c89) · [`strlen`](./13-characters-and-strings.md#length-and-capacity-c89) · [Copying](./13-characters-and-strings.md#comparing-and-copying-c89) · [Line endings](./13-characters-and-strings.md#removing-a-line-ending-c89) |
| 14. [Multidimensional arrays](./14-multidimensional-arrays.md) | [Indexing](./14-multidimensional-arrays.md#rows-and-columns-c89) · [Storage](./14-multidimensional-arrays.md#how-rows-are-stored-c89) · [Row pointers](./14-multidimensional-arrays.md#pointers-to-rows-and-arrays-of-pointers-c89) · [Runtime width](./14-multidimensional-arrays.md#choosing-the-width-at-runtime-c99) <sup>C99</sup> |
| 15. [Structures and unions](./15-structures-and-unions.md) | [Members](./15-structures-and-unions.md#defining-and-copying-a-structure-c89) · [Unions](./15-structures-and-unions.md#tracking-the-value-in-a-union-c89) · [Designators and compound literals](./15-structures-and-unions.md#designated-initializers-and-compound-literals-c99) <sup>C99</sup> · [Flexible arrays](./15-structures-and-unions.md#flexible-array-members-c99) <sup>C99</sup> |
| 16. [Enumerations and typedef](./16-enumerations-and-typedef.md) | [`enum`](./16-enumerations-and-typedef.md#naming-integer-values-c89) · [`typedef`](./16-enumerations-and-typedef.md#type-aliases-c89) · [Incomplete types](./16-enumerations-and-typedef.md#naming-a-type-before-it-is-complete-c89) · [Lookup tables](./16-enumerations-and-typedef.md#designated-lookup-tables-c99) <sup>C99</sup> |
| 17. [Bitwise operations and bit-fields](./17-bitwise-operations-and-bit-fields.md) | [Bits](./17-bitwise-operations-and-bit-fields.md#reading-a-bit-pattern-c89) · [Masks](./17-bitwise-operations-and-bit-fields.md#flags-and-masks-c89) · [Shifts](./17-bitwise-operations-and-bit-fields.md#shifting-safely-c89) · [Bit-fields](./17-bitwise-operations-and-bit-fields.md#bit-fields-in-a-structure-c89) |
| 18. [Dynamic memory management](./18-dynamic-memory-management.md) | [Allocators](./18-dynamic-memory-management.md#choosing-an-allocator-c89) · [Size checks](./18-dynamic-memory-management.md#allocating-an-array-c89) · [`realloc`](./18-dynamic-memory-management.md#resizing-without-losing-data-c89) · [`free`](./18-dynamic-memory-management.md#ownership-and-cleanup-c89) |
| 19. [Function pointers and callbacks](./19-function-pointers-and-callbacks.md) | [Syntax](./19-function-pointers-and-callbacks.md#reading-the-declaration-c89) · [Callbacks](./19-function-pointers-and-callbacks.md#passing-a-rule-to-a-function-c89) · [Context](./19-function-pointers-and-callbacks.md#passing-context-to-a-callback-c89) · [`qsort`](./19-function-pointers-and-callbacks.md#sorting-with-qsort-c89) · [Signatures](./19-function-pointers-and-callbacks.md#matching-signatures-c89) |
| 20. [Variadic functions](./20-variadic-functions.md) | [`...`](./20-variadic-functions.md#reading-a-known-number-of-arguments-c89) · [`va_arg`](./20-variadic-functions.md#choosing-the-type-for-va_arg-c89) · [`vprintf`](./20-variadic-functions.md#passing-a-list-along-c89) · [`va_copy`](./20-variadic-functions.md#making-a-second-pass-c99) <sup>C99</sup> |
| 21. [Preprocessor and macros](./21-preprocessor-and-macros.md) | [Macros](./21-preprocessor-and-macros.md#defining-a-macro-c89) · [Version checks](./21-preprocessor-and-macros.md#conditional-compilation-c89) · [`#` and `##`](./21-preprocessor-and-macros.md#turning-tokens-into-text-or-names-c89) · [`__VA_ARGS__`](./21-preprocessor-and-macros.md#variadic-macros-c99) <sup>C99</sup> |
| 22. [Header files and modular programming](./22-header-files-and-modular-programming.md) | [Guards](./22-header-files-and-modular-programming.md#the-public-interface-c89) · [Definitions](./22-header-files-and-modular-programming.md#the-implementation-c89) · [Separate builds](./22-header-files-and-modular-programming.md#the-caller-and-the-build-c89) · [Opaque handles](./22-header-files-and-modular-programming.md#an-opaque-handle-c89) · [`inline`](./22-header-files-and-modular-programming.md#small-helpers-in-a-header-c99) <sup>C99</sup> |
| 23. [Standard input and output](./23-standard-input-and-output.md) | [`printf`](./23-standard-input-and-output.md#printing-values-c89) · [`fgets`](./23-standard-input-and-output.md#reading-characters-and-lines-c89) · [`scanf`](./23-standard-input-and-output.md#scanning-fields-c89) · [`snprintf`](./23-standard-input-and-output.md#formatting-into-a-buffer-c99) <sup>C99</sup> |
| 24. [Files and streams](./24-files-and-streams.md) | [Modes](./24-files-and-streams.md#choosing-a-mode-c89) · [Update streams](./24-files-and-streams.md#writing-and-reading-the-same-file-c89) · [`EOF`](./24-files-and-streams.md#recognizing-the-end-of-input-c89) · [Position](./24-files-and-streams.md#saving-and-restoring-a-position-c89) |
| 25. [Command-line arguments](./25-command-line-arguments.md) | [`argc` and `argv`](./25-command-line-arguments.md#counting-the-arguments-c89) · [`strtol`](./25-command-line-arguments.md#reading-a-quantity-c89) · [Bad input](./25-command-line-arguments.md#diagnosing-bad-input-c89) |
| 26. [Error handling and assertions](./26-error-handling-and-assertions.md) | [Return values](./26-error-handling-and-assertions.md#recognizing-failure-c89) · [`errno`](./26-error-handling-and-assertions.md#reading-errno-c89) · [`assert`](./26-error-handling-and-assertions.md#checking-assumptions-c89) · [Cleanup](./26-error-handling-and-assertions.md#a-shared-cleanup-path-c89) · [Exit status](./26-error-handling-and-assertions.md#leaving-the-program-c89) |
| 27. [Standard library](./27-standard-library.md) | [Headers](./27-standard-library.md#finding-a-header-c89) · [`memmove`](./27-standard-library.md#copying-bytes-safely-c89) · [Additions](./27-standard-library.md#more-library-facilities-c99) <sup>C99</sup> · [`<inttypes.h>`](./27-standard-library.md#printing-an-integer-by-width-c99) <sup>C99</sup> |
| 28. [Undefined behavior and portability](./28-undefined-behavior-and-portability.md) | [Behavior categories](./28-undefined-behavior-and-portability.md#four-kinds-of-behavior-c89) · [Overflow](./28-undefined-behavior-and-portability.md#checking-before-adding-c89) · [Common traps](./28-undefined-behavior-and-portability.md#common-traps-c89) · [Edition differences](./28-undefined-behavior-and-portability.md#portability-across-editions-c99) <sup>C99</sup> |

## Trying the examples

Save each C block under the filename shown above it. In
[chapter 22](./22-header-files-and-modular-programming.md) there
are two independent builds. Keep `packing.h`, `packing.c` and
`checkout.c` together for the first. For the second, open the
implementation and save `bin.h`, `bin.c` and `bin_test.c` together.
Each C file in the other chapters is a complete program.

With GCC and a shell, try one example from each edition.

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra receipt.c -o receipt
./receipt

gcc -std=c99 -pedantic-errors -Wall -Wextra ticket_batch.c -o ticket_batch
./ticket_batch
```

- A comment like `/* => 4 */` shows the expected output.
- [Chapter 25](./25-command-line-arguments.md) takes arguments.
  Run it with `./order "green tea" 3` after compiling.
- Open **Under the hood** for a short explanation of how a result
  follows from the language rules or a typical implementation.

**Why might a C99 example build in C89 mode?** Some systems expose
extra library headers even in a strict compiler mode. For example,
`stock.c` can compile if the system supplies `<stdbool.h>` and
`<stdint.h>`. The marks describe what the selected edition guarantees.

<details>
<summary><strong>Reading alongside Kernighan and Ritchie</strong> · Where is this topic in the book?</summary>

Use the section numbers from the second edition of *The C Programming
Language*. The guide places newer C99 features next to their C89
counterparts.

| In this guide | In the book |
|---|---|
| Programs and builds, 1–2 | §1.1 and appendix A.12 |
| Types, expressions and control flow, 3–7 | Chapters 2–3 and appendix B.11 |
| Functions and scope, 8–9 | §§4.1–4.4, 4.6–4.10 |
| Arrays, pointers and strings, 10–14 | §§5.1–5.9 and appendix B.3 |
| Records, aliases and bits, 15–17 | Chapter 6 and §§2.3, 2.9 |
| Allocation, callbacks and variadic calls, 18–20 | §§5.11, 7.3 and appendices B.5, B.7 |
| Macros and headers, 21–22 | §§4.5, 4.11 and appendix A.12 |
| Streams, arguments and errors, 23–26 | Chapter 7, §5.10 and appendix B.6 |
| Library and portability, 27–28 | Appendices A and B |

</details>

## API design

Start with the call you want to write. The examples below adapt
ideas from Martin Reddy's *API Design for C++*, 2nd ed., to C
functions, headers and data structures.

| Question for a library author | Examples | Book chapters |
|---|---|---|
| What can a caller tell from the declaration? | [Preconditions and results](./8-functions-and-prototypes.md#reading-a-prototype-c89) · [Array lengths](./10-arrays.md#counting-and-passing-elements-c89) · [Named options](./15-structures-and-unions.md#designated-initializers-and-compound-literals-c99) <sup>C99</sup> | 2, 4, 11 |
| How large should the output buffer be? | [Complete copy or no change](./13-characters-and-strings.md#comparing-and-copying-c89) · [`snprintf` sizing](./23-standard-input-and-output.md#formatting-into-a-buffer-c99) <sup>C99</sup> | 4–5 |
| What belongs in the public header? | [Naming functions](./9-scope-linkage-and-storage-duration.md#linkage-across-files-c89) · [Opaque handles](./22-header-files-and-modular-programming.md#an-opaque-handle-c89) · [Who releases a result?](./18-dynamic-memory-management.md#ownership-and-cleanup-c89) | 2, 5 |
| How can a caller supply a rule? | [Callback context and lifetime](./19-function-pointers-and-callbacks.md#passing-context-to-a-callback-c89) | 3–5 |
| What should keep working after an update? | [Old clients](./2-compilation-and-linking.md#changing-a-library-c89) · [Record layout](./15-structures-and-unions.md#defining-and-copying-a-structure-c89) · [Stable codes](./16-enumerations-and-typedef.md#naming-integer-values-c89) · [Failure tests](./26-error-handling-and-assertions.md#recognizing-failure-c89) | 10–12 |

To see the same API from another language, build the
[C++23 client](../cpp/23-memory-management-and-raii.md#owning-a-c-handle)
with the C implementation from chapter 22.

## Further reading

- Brian W. Kernighan and Dennis M. Ritchie, *The C Programming Language*, 2nd ed. Chapters 1–7 introduce ANSI C. Appendices A and B cover the language and library.
- The [ANSI C draft](https://port70.net/`nsz/c/c89/c89-draft.html) covers external names in §3.1.2 and incomplete types in §3.1.2.5.
- [WG14's C standards index](https://www.open-std.org/jtc1/sc22/wg14/www/standards.html) identifies the editions and their published corrections.
- [WG14 N1256](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1256.pdf) combines C99 and its three technical corrigenda. See section 6 for the language and section 7 for the library.
- [GCC language standards](https://gcc.gnu.org/onlinedocs/gcc/Standards.html) explains why GCC also calls the C89 baseline C90.
- [GCC build options](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html) describes the steps from source to executable.
