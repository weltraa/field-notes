<a id="readme-top"></a>

## Preprocessor, headers and modules

Suppose two programs need the same price calculation. We can share
a header with `#include` or export a declaration from a named module.
We'll build both versions so we can see what changes for the caller.

### When to use the preprocessor

The preprocessor works with tokens before C++ type checking. Use it
when a decision has to happen that early.

| Task | Good fit |
|---|---|
| Include declarations from another file | `#include "prices.hpp"` |
| Test whether a header can be found | `#if __has_include(<print>)` |
| Check library support after including `<version>` | `#if defined(__cpp_lib_print) && __cpp_lib_print >= 202207L` |
| Name a fixed price | `inline constexpr int price = 250;` in a header |
| Apply a calculation to different types | A [constrained function template](./26-concepts-and-constraints.md) |
| Choose code based on a type | `if constexpr` inside a template |

A macro such as `#define TWICE(x) ((x) + (x))` evaluates an
argument like `read_price()` twice. A function evaluates the argument
once and can reuse its parameter. The compiler can still inline it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sharing a header

Save these two files side by side. A header should bring in the
declarations it needs and leave the caller's name lookup alone.

`prices.hpp`

```cpp
#ifndef SHOP_PRICES_HPP
#define SHOP_PRICES_HPP

namespace shop {
constexpr int sample_price()
{
    return 250;
}
}

#endif
```

`header_price.cpp`

```cpp
#include "prices.hpp"
#include <print>

int main()
{
    std::println("{}", shop::sample_price()); // => 250
}
```

```sh
g++ -std=c++23 header_price.cpp -o header_price
./header_price
```

The **include guard** prevents repeated inclusion within one
translation unit. The `constexpr` function is implicitly `inline`,
which permits the same definition in several translation units.
Keep a global `using namespace` directive out of a header. Every
including file would inherit it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Hiding an implementation

Suppose a ticket desk must reject a second visit with the same
ticket. The client needs one operation, `admit`. Should every
client have to include `<set>` just because we use a set today?

**Pimpl** means *pointer to implementation*. The header declares
a private type and owns it through a pointer. Only the source file
needs the type's definition.

`gate.hpp`

```cpp
#ifndef SHOP_GATE_HPP
#define SHOP_GATE_HPP

#include <memory>

class Gate {
public:
    Gate();
    ~Gate();
    Gate(const Gate&) = delete;
    Gate& operator=(const Gate&) = delete;

    [[nodiscard]] bool admit(unsigned ticket);

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};

#endif
```

<details>
<summary><strong>Implementation and client</strong> · Try the same ticket twice</summary>

`gate.cpp`

```cpp
#include "gate.hpp"
#include <set>

struct Gate::Impl {
    std::set<unsigned> used;
};

Gate::Gate() : impl_{std::make_unique<Impl>()} {}
Gate::~Gate() = default;

bool Gate::admit(unsigned ticket)
{
    return impl_->used.insert(ticket).second;
}
```

`visit.cpp`

```cpp
#include "gate.hpp"
#include <print>

int main()
{
    Gate gate;
    std::println("{}", gate.admit(42)); // => true
    std::println("{}", gate.admit(42)); // => false
}
```

```sh
g++ -std=c++23 -Wall -Wextra -pedantic-errors -c visit.cpp
g++ -std=c++23 -Wall -Wextra -pedantic-errors -c gate.cpp
g++ visit.o gate.o -o visit
./visit
```

The set's `insert` returns a pair. Its second field tells us
whether this call inserted a new ticket. Try replacing `<set>`
and `std::set` with `<unordered_set>` and `std::unordered_set`.
Only `gate.cpp` changes. Repeat the last three commands. The old
`visit.o` should still give us `true` followed by `false`.

</details>

**Why define the destructor in the source file?** The default
deleter needs the complete `Impl` when it destroys the object.
By the time the compiler sees the defaulted destructor, it knows
the fields. Each gate keeps its own ticket history. We disable
copying to avoid duplicating that history. The declared destructor
also prevents implicit moves.

Changing the collection leaves the public layout and header
dependencies alone. The cost is one allocation for `Impl` per
gate and an extra pointer access to reach the set. For a tiny
record copied in a tight loop, measure that cost first. Pimpl
alone cannot guarantee [binary compatibility](./2-compilation-and-linking.md#changing-a-published-interface).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Exporting a named module

A module controls which declarations its users can access.
Here only `sample_price` needs to be public.

`prices.cppm`

```cpp
export module prices;

namespace shop {
constexpr int cents_per_sample = 250;

export constexpr int sample_price()
{
    return cents_per_sample;
}
}
```

`module_price.cpp`

```cpp
#include <print>
import prices;

int main()
{
    std::println("{}", shop::sample_price()); // => 250
}
```

Build the interface first. GCC 14 uses `-fmodules-ts` and stores
the compiled interface in `gcm.cache/` by default. Run both
commands from the same directory so the importer can find it.

```sh
g++ -std=c++23 -fmodules-ts -x c++ -c prices.cppm -o prices.o
g++ -std=c++23 -fmodules-ts module_price.cpp prices.o -o module_price
./module_price
```

`import prices;` makes the exported function available by its
qualified name. It doesn't export `shop::cents_per_sample` to the
caller. The header and module examples are separate programs.
Choose one interface for each build.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What changes at build time?

<details>
<summary><strong>Under the hood</strong> · Does importing a module paste its source into the caller?</summary>

A textual include makes the header's contents part of the current
translation unit. With a named module, the compiler can read a
previously compiled interface. Macros defined inside that module
don't become macros in the importing file. The build still needs
to supply any required object code at link time.

</details>

A widely used header can cost time every time a source file parses
it. A compiled interface can save repeated work, but its users
have to wait until it's built. Compare clean builds and incremental
rebuilds separately. Switching to a module alone gives no guarantee
of faster execution.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [39. Files and filesystem](./39-files-and-filesystem.md) · [Contents](./README.md#contents) · [41. Numerics and random numbers](./41-numerics-and-random-numbers.md) →
