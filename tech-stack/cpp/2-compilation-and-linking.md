<a id="readme-top"></a>

## Compilation and linking

A source file can compile successfully and still fail to produce an
executable. The **compiler** checks one translation unit at a time.
The **linker** brings together the pieces the program needs.

### Following a build

Suppose a delivery costs 50 cents per box. We can examine every
stage of the build using the same small program.

`shipping_cost.cpp`

```cpp
#include <print>

constexpr int rate_in_cents = 50;

int main()
{
    constexpr int boxes = 3;
    std::println("{} cents", boxes * rate_in_cents); // => 150 cents
}
```

These are GCC commands. The first two let us inspect intermediate
results. The last three build and run the program.

```sh
g++ -std=c++23 -E shipping_cost.cpp -o shipping_cost.ii
g++ -std=c++23 -S shipping_cost.cpp -o shipping_cost.s
g++ -std=c++23 -Wall -Wextra -pedantic-errors -c shipping_cost.cpp -o shipping_cost.o
g++ shipping_cost.o -o shipping_cost
./shipping_cost
```

| Output | What it contains |
|---|---|
| `shipping_cost.ii` | Preprocessed source, including expanded macros and included headers. |
| `shipping_cost.s` | Assembly instructions for the target. |
| `shipping_cost.o` | Machine code, data and references that may still need definitions. |
| `shipping_cost` | An executable linked with the necessary runtime and libraries. |

After preprocessing, a source file and the declarations it includes
form a **translation unit**. For a project with several files,
compile each source separately and pass all the required object
files to `g++` at link time.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Diagnosing a build failure

| Symptom | Look here first |
|---|---|
| Header missing | Check spelling, include paths and the installed standard library. |
| Name undeclared | Include the header that declares it. Check its namespace and scope. |
| No matching function | Check the argument types, qualifiers and constraints. |
| Undefined reference | Find the definition. Was its object file linked? Does the signature match? |
| Multiple definitions | Look for a function body or variable definition in a shared header. |

**Why might `<print>` be missing with `-std=c++23`?** The language
front end and the standard library supply different features. The
switch selects a dialect. A build still needs an implementation
of the library facilities the program uses. See
[feature tests](./40-preprocessor-headers-and-modules.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What has to agree across files?

The **one definition rule** allows a class definition or an inline
function definition to appear in multiple ordinary translation
units under specific conditions. In practice, put the definition in
one header and keep its tokens and the meaning of its names
consistent wherever it is included.

For a shared non-inline function, publish one declaration in the
header and give the program one definition in a source file.
Include the header in that source file too.

<details>
<summary><strong>Under the hood</strong> · Why might a linker show a long, unfamiliar name?</summary>

C++ supports [overloads](./10-functions-and-overloading.md).
Implementations commonly encode a function's namespace and parameter
types in its symbol. This is called *name mangling*. A declaration
taking `int` and a definition taking `long` may end up referring
to two different symbols.

</details>

A binary interface, or **ABI**, also covers calling conventions and
object layout. If a library has to work across different compilers,
keep a small C-compatible interface on the outside. For instance,
`extern "C" int shop_count(int item_id) noexcept;` uses C language
linkage. Agree on the platform ABI and the meaning of each result.
Keep C++ containers, exception handling and ownership inside the
implementation. Language linkage alone can't make those portable.
If C++ implements that function, catch exceptions at the boundary
and translate them into a documented result. `noexcept` alone would
terminate the program if an exception escaped.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Changing a published interface

An **application programming interface** (API) includes the types,
operations and behavior a library promises. Suppose we replace
`int fee(int boxes);` with `int fee(int boxes, int rush = 0);`.
The call `fee(3)` still looks right. What else could break?

| Compatibility | Try this with an existing client |
|---|---|
| Source | Recompile it. `fee(3)` still compiles, but `int (*quote)(int) = fee;` no longer matches. |
| Binary | Link an old object file against the new library. It can still need the original one-argument symbol. |
| Behavioral | Run the old pricing tests. A different rounding rule could change the bill even when the code builds. |

If the original operation must stay available, keep its signature
and symbol. It can delegate to a new `rush_fee` calculation
with the original policy. If callers should migrate, a declaration
such as `[[deprecated("Use rush_fee(boxes, 0)")]] int fee(int boxes);`
can point them to the replacement while the old call still works.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Build time and runtime

- Use `-g -Og` for a build intended for debugging. Use an optimized
  build such as `-O2` for [performance measurements](./46-undefined-behavior-and-portability.md).
- Changing a widely included header can force many files to rebuild.
  Move private implementation details into a source file when callers
  don't need to see them.
- `inline` affects the definition rules. A compiler can inline a call
  without that keyword. Link-time optimization, enabled in GCC with
  `-flto` at compile and link time, can expose more opportunities
  across files at the cost of extra build work.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Fundamental types and limits](./3-fundamental-types-and-limits.md) →
