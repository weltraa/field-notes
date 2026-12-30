<a id='top'></a>

## Preprocessor and headers

The preprocessor <sup>C++98</sup> operates on tokens before C++ type
checking. Use it to include declarations and select code based on
available headers or features.

### Conditional compilation

`__has_include(<print>)` <sup>C++17</sup> checks whether the header can be
found. For library support, include `<version>` <sup>C++20</sup> and check
the feature-test macro. For example, `__cpp_lib_print >= 202207L` tests
for the original C++23 printing facility.

A macro like `#define TWICE(x) ((x) + (x))` expands `TWICE(read())`
into two calls. A function evaluates its argument once. For a typed
constant in a header, use an `inline constexpr` variable <sup>C++17</sup>.
For type-dependent behavior, use a [constrained template][concepts] or
`if constexpr` <sup>C++17</sup>.

[concepts]: ./30-concepts-and-constraints.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sharing a header

A header should include its own dependencies. Keep global `using namespace`
directives out of headers because they affect name lookup in every file
that includes them.

**`units.hpp`**

```cpp
#ifndef NOTES_UNITS_HPP
#define NOTES_UNITS_HPP

namespace units {
constexpr double seconds(double minutes)
{
    return minutes * 60;
}
}

#endif
```

**`main.cpp`**

```cpp
#include "units.hpp"
#include <print>

int main()
{
    std::println("{}", units::seconds(1.5)); // => 90
}
```

```sh
g++ -std=c++23 main.cpp -o main
./main
```

The include guard prevents repeated inclusion in one translation unit.
A `constexpr` function <sup>C++11</sup> is implicitly `inline`. The same
header definition can appear in multiple translation units under the
[one-definition rule](./02-compilation-and-linking.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Hiding an implementation

**Pimpl** means *pointer to implementation*. The header declares a private
type and stores a pointer to it. Only the implementation needs to include
the container that records previously seen IDs.

**`history.hpp`**

```cpp
#ifndef NOTES_HISTORY_HPP
#define NOTES_HISTORY_HPP

#include <memory>

class History {
public:
    History();
    ~History();
    History(const History&) = delete;
    History& operator=(const History&) = delete;

    [[nodiscard]] bool record(unsigned id);

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};

#endif
```

**`history.cpp`**

```cpp
#include "history.hpp"
#include <set>

struct History::Impl {
    std::set<unsigned> ids;
};

History::History() : impl_{std::make_unique<Impl>()} {}
History::~History() = default;

bool History::record(unsigned id)
{
    return impl_->ids.insert(id).second;
}
```

**`client.cpp`**

```cpp
#include "history.hpp"
#include <print>

int main()
{
    History history;
    std::println("{}", history.record(42)); // => true
    std::println("{}", history.record(42)); // => false
}
```

```sh
g++ -std=c++23 -c client.cpp
g++ -std=c++23 -c history.cpp
g++ client.o history.o -o client
./client
```

The default deleter needs a complete `Impl`. Define the destructor
after `Impl` in the source file. Each object owns its own history.
Copying is disabled and declaring the destructor suppresses implicit moves.

Replace `<set>` and `std::set` with `<unordered_set>` and `std::unordered_set`
in `history.cpp`. Repeat the last three commands. The original `client.o`
still works because both insertions report success through `.second`
and the public layout stays the same.

Pimpl limits header dependencies at the cost of an allocation and an
extra pointer access here. It cannot guarantee [binary compatibility][abi]
on its own.

[abi]: ./02-compilation-and-linking.md#changing-a-published-interface

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [45. Files and filesystem](./45-files-and-filesystem.md) ·
[Contents](./README.md#contents) ·
[47. Modules](./47-modules.md) →
