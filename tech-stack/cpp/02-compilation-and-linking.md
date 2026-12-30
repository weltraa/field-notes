<a id='top'></a>

## Compilation and linking

A **compiler** checks a translation unit and can generate an object
file. A **linker** combines object files and libraries to resolve
references and build an executable.

### Following a build

Save this program as `build.cpp`.

```cpp
#include <print>

int main()
{
    constexpr int width = 8;
    constexpr int height = 6;
    std::println("{}", width * height); // => 48
}
```

After preprocessing, a source file and the content it includes form
a **translation unit**. GCC can stop at several stages of a build.

```sh
g++ -std=c++23 -E build.cpp -o build.ii
g++ -std=c++23 -S build.cpp -o build.s
g++ -std=c++23 -Wall -Wextra -pedantic-errors -c build.cpp -o build.o
g++ build.o -o build
./build
```

| Output | Contents |
|---|---|
| `build.ii` | Preprocessed source with included headers and expanded macros |
| `build.s` | Assembly instructions for the target |
| `build.o` | Machine code, data and references to resolve at link time |
| `build` | Executable linked with the required libraries |

For several source files, compile each with `-c`. Pass all required
object files to `g++` at link time.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Diagnosing a build failure

| Symptom | Check first |
|---|---|
| Missing header | Spelling, include paths and library support |
| Undeclared name | Required header, scope and namespace |
| No matching function | Argument types, qualifiers and constraints |
| Undefined reference | Missing object file or mismatched signature |
| Multiple definitions | Non-inline definitions in shared headers |

`-std=c++23` selects a language dialect. The compiler and standard
library may support different features. A missing `<print>` header
can indicate an older library. Use
[feature tests](./46-preprocessor-and-headers.md) to check availability.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### What has to agree across files?

The **one-definition rule** <sup>C++98</sup> allows at most one
definition of a given class, function or variable per translation unit.
For a shared non-inline function, put its declaration in a header and
its definition in one source file. Include the header there too so the
compiler can check the signature.

A class or `inline` function can have definitions in multiple ordinary
translation units under specific conditions. Keep the same tokens
and consistent name lookup by sharing a single header. A violation
can escape detection even when linking succeeds.

An **application binary interface** (ABI) covers details such as
calling conventions, symbol names and object layout. C++ compilers
often encode namespaces and parameter types into a function's symbol
to distinguish [overloads](./10-functions-and-overloading.md). This is
*name mangling*. A declaration taking `int` and a definition taking
`long` can produce different symbols.

For a cross-compiler library, agree on a platform ABI and expose a
small C-compatible interface. A C++ declaration such as
`extern "C" int read_count(int id) noexcept;` requests C language
linkage. Document the result codes and keep C++ containers and
ownership details inside the library.

Catch exceptions at that boundary and translate them into documented
errors. An exception escaping a `noexcept` function calls `std::terminate`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Changing a published interface

An **application programming interface** (API) specifies types,
operations and behavior. Suppose a library replaces `int scale(int);`
with `int scale(int, int factor = 2);`. Check three kinds of compatibility.

- **Source.** Recompile the client. `scale(3)` still works, but
  `int (*f)(int) = scale;` requires a one-parameter function.
- **Binary.** Link an old object file against the new library.
  It can still require the original one-parameter symbol.
- **Behavioral.** Run existing tests. A change in rounding or error
  handling can alter results even if the program builds.

To preserve existing clients, keep the original function and let it
delegate to the new implementation with the original policy. Remove
the default from the two-parameter overload to avoid ambiguity.
Use `[[deprecated("Use scale(value, factor)")]]` <sup>C++14</sup>
on the old declaration when callers should migrate.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Build time and runtime

- With GCC, use `-g -Og` for debugging. Use an optimized build such as
  `-O2` for [measurements](./54-performance-and-measurement.md).
- A change in a widely included header can trigger many recompilations.
  Keep private implementation details in source files when possible.
- `inline` affects definition rules. The optimizer can inline calls
  even without that keyword. GCC's `-flto` at compile and link time
  enables optimization across files at the cost of extra build work.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [01. Program structure](./01-program-structure.md) ·
[Contents](./README.md#contents) ·
[03. Fundamental types and limits](./03-fundamental-types-and-limits.md) →
