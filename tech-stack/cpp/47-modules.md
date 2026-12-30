<a id='top'></a>

## Modules

A named module <sup>C++20</sup> exposes selected declarations through
`export`. An `import` makes those declarations available to the caller.
A module can contain several namespaces and a namespace can span modules.

### Exporting a named module

This is a separate build of the [header example][header]. The multiplier
is an implementation detail. The caller only needs `units::seconds`.

[header]: ./46-preprocessor-and-headers.md#sharing-a-header

**`units.cppm`**

```cpp
export module units;

namespace units {
constexpr double seconds_per_minute = 60;

export constexpr double seconds(double minutes)
{
    return minutes * seconds_per_minute;
}
}
```

**`main.cpp`**

```cpp
#include <print>
import units;

int main()
{
    std::println("{}", units::seconds(1.5)); // => 90
}
```

The module interface exports `seconds`. An importer cannot look up
`units::seconds_per_minute`. Macros defined inside a named module
also stay out of the importing file.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Building the interface

Compile the interface before its importers and link the required object
files. These commands use GCC 16.2 in a fresh directory.

```sh
g++ -std=c++23 -fmodules -c units.cppm -o units.o
g++ -std=c++23 -fmodules main.cpp units.o -o main
./main
```

GCC stores its compiled module interface in `gcm.cache/` by default.
Keep both commands in the same directory. Compiler flags and interface
file formats depend on the toolchain.

A textual include adds the header to each translation unit. A compiler
can reuse a compiled interface, but importers must wait for it to be
built. Measure clean builds and incremental rebuilds separately.
Changing the build structure alone need not affect execution speed.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [46. Preprocessor and headers](./46-preprocessor-and-headers.md) ·
[Contents](./README.md#contents) ·
[48. Numerics and random numbers](./48-numerics-and-random-numbers.md) →
