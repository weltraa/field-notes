<a id='top'></a>

## Memory management and RAII

**Resource Acquisition Is Initialization** (RAII) <sup>C++98</sup> ties
responsibility for a resource to an object's lifetime. When the owner
is destroyed, its destructor releases the resource.

### Choosing storage

| Need | Owner |
|---|---|
| One value for the current calculation | A local variable |
| A fixed number of elements | `std::array<T, N>` |
| A sequence that can grow | `std::vector<T>` |
| Text that must survive the input operation | `std::string` |
| A separately allocated object with one owner | `std::unique_ptr<T>` |

A local vector has automatic storage duration. It can own a large
dynamic allocation, destroy its elements and release that storage when
it leaves scope. `reserve(n)` requests capacity without creating elements.
`std::vector<int> nums(n);` already contains `n` elements.

A `new` expression <sup>C++98</sup> allocates storage and initializes an
object. A matching `delete` destroys it and releases the storage. Array
allocation with `new[]` requires `delete[]`. Prefer a container or
[smart pointer](./28-smart-pointers-and-ownership.md) to managing these
pairs manually.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Wrapping a resource

A `std::FILE*` from `std::tmpfile` needs `std::fclose`. Define a
**deleter** that knows this convention and give the handle to its
owner immediately.

```cpp
#include <cstdio>
#include <cstdlib>
#include <memory>
#include <print>

struct CloseFile {
    void operator()(std::FILE* file) const noexcept
    {
        std::fclose(file);
    }
};

using File = std::unique_ptr<std::FILE, CloseFile>;

int main()
{
    const File file{std::tmpfile()};
    if (!file) {
        return EXIT_FAILURE;
    }

    if (std::fputs("data\n", file.get()) == EOF ||
        std::fflush(file.get()) != 0) {
        return EXIT_FAILURE;
    }

    std::println("Record written"); // => Record written
}
```

`get()` lends the pointer while `file` retains ownership. The wrapper
needs no additional dynamic allocation. Here the file is temporary.
When a final close error matters, provide an explicit operation that
checks it before reporting success. A destructor cannot return a status.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Owning a C handle

Save `bin.h` and `bin.c` from the [C guide's opaque handle][bin-api]
beside the client. The header supplies C language linkage and keeps
the layout of `bin` private.

[bin-api]: ../c/02-compilation-and-linking.md#opaque-handles

**`bin.cpp`**

```cpp
#include "bin.h"
#include <cstdlib>
#include <memory>
#include <print>

using Bin = std::unique_ptr<bin, decltype(&bin_destroy)>;

[[nodiscard]] Bin open_bin(unsigned capacity)
{
    return Bin{bin_create(capacity), &bin_destroy};
}

int main()
{
    const auto station = open_bin(6);
    if (!station || !bin_add(station.get(), 4)) {
        return EXIT_FAILURE;
    }
    const auto remaining = bin_space(station.get());
    std::println("{} spaces left", remaining); // => 2 spaces left
}
```

Compile the implementation as C and link the object file with the
C++23 client.

```sh
gcc -std=c99 -pedantic-errors -Wall -Wextra -c bin.c -o bin.o
g++ -std=c++23 -pedantic-errors -Wall -Wextra bin.cpp bin.o -o station
./station
```

`decltype(&bin_destroy)` names the function pointer type. The factory
supplies the actual function pointer. Every successful creation now has
one matching call to `bin_destroy`, including when `bin_add` fails.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Cleanup paths

RAII needs no separate cleanup registry. At the closing brace or on an
early `return`, fully constructed automatic objects are destroyed in
reverse construction order. The same cleanup
happens during [stack unwinding](./42-error-handling-and-exceptions.md)
when an exception travels to a handler outside the block.

Returning from `main` destroys its automatic objects. Calling `std::exit`
directly skips automatic objects in the active calls. Abrupt termination
can also bypass cleanup.

The same ownership pattern applies to streams and locks. Borrow a
resource for temporary access and move its owner to transfer the
responsibility for cleanup.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [26. Object lifetime](./26-object-lifetime.md) ·
[Contents](./README.md#contents) ·
[28. Smart pointers and ownership](./28-smart-pointers-and-ownership.md) →
