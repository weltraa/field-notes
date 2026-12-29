<a id="readme-top"></a>

## Memory management and RAII

A resource needs an owner that knows how to release it. **Resource
Acquisition Is Initialization** (RAII) ties that responsibility to
an object's lifetime. When the owner is destroyed, cleanup happens
automatically.

### Choosing storage

| What we need | A useful owner |
|---|---|
| One value for the current calculation | An ordinary local variable |
| A fixed number of elements | `std::array<T, N>` |
| A sequence whose size changes at runtime | `std::vector<T>` |
| Text that survives the input operation | `std::string` |
| A separately allocated object with one owner | `std::unique_ptr<T>` |

A local vector can own a large allocation. The vector itself has
automatic storage duration. Its elements live in storage managed
by the vector. When the vector goes out of scope, it destroys the
elements and releases that storage.

Try `reserve(n)` when building a vector with a known approximate
final count. It requests capacity without constructing `n` elements.
`std::vector<int> values(n);` already contains `n` elements.
Reallocation invalidates pointers, references and iterators into
the old storage.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Wrapping a resource

Even a C interface can take part in RAII. Suppose a library needs a
temporary `std::FILE*`. The library only borrows it during a call.
We want to close it on every path out of the function.

`scratch_file.cpp`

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

    if (std::fputs("tea\n", file.get()) == EOF ||
        std::fflush(file.get()) != 0) {
        return EXIT_FAILURE;
    }

    std::println("Record written"); // => Record written
}
```

`std::tmpfile` returns a handle or a null pointer. We immediately
give the handle to `File`. Its **deleter**, `CloseFile`, describes
the cleanup required by this interface. `get()` exposes a borrowed
pointer. The owner still has the responsibility for closing it.

**What if closing can fail?** A destructor can't report a return
value to the caller. Here the data is temporary. For a file we
must keep, explicitly check the final close operation before
reporting success. See [files and filesystem](./39-files-and-filesystem.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Owning a C handle

The [packing bin in the C guide](../c/22-header-files-and-modular-programming.md#an-opaque-handle-c89)
has a public header and a private layout. Save `bin.h` and `bin.c`
beside this client. How can we arrange for `bin_destroy` to run
even on an early return?

`packing_station.cpp`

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
    std::println("{} spaces left", bin_space(station.get())); // => 2 spaces left
}
```

Compile the C implementation as C and link the object file with
the C++23 client. The shared header supplies the
[language linkage](./2-compilation-and-linking.md#what-has-to-agree-across-files).

```sh
gcc -std=c89 -pedantic-errors -Wall -Wextra -c bin.c -o bin.o
g++ -std=c++23 -pedantic-errors -Wall -Wextra packing_station.cpp bin.o -o station
./station
```

`decltype(&bin_destroy)` names the function pointer type. The
factory supplies the actual function pointer once. A nonempty
owner calls it on destruction, including when `bin_add` fails.
The C library knows how to release its own storage. The C++ client
never needs to see the fields or allocate a second bin.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Cleanup paths

| When we leave a block… | What happens to its local owners? |
|---|---|
| At the closing brace | They are destroyed in reverse construction order. |
| Through an early `return` | The same cleanup happens. |
| While an exception travels to a handler outside the block | Completed local objects are destroyed during stack unwinding. |

<details>
<summary><strong>Under the hood</strong> · Does RAII need a cleanup registry?</summary>

For a local object, the compiler can determine where its lifetime
ends. It arranges for the destructor to run on ordinary exits and
during exception unwinding. In our example, that eventually calls
`std::fclose` for a non-null handle. The wrapper itself needs no
extra dynamic allocation.

</details>

Returning from `main` destroys its automatic objects. Calling
`std::exit` directly skips the automatic objects in the active
calls. Abrupt process termination can also bypass cleanup.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping ownership clear

- Return a value when the caller needs an independent result.
- Use a [reference or pointer](./13-references-and-pointers.md)
  for temporary access. Keep the owner alive for the entire use.
- To transfer responsibility, move the owner. Avoid exposing
  separate `new` and `delete` calls to every caller.
- The same design applies to a file stream, a
  [scoped lock](./43-concurrency-and-multithreading.md) or any
  other resource with paired acquisition and release operations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [22. Value categories and move semantics](./22-value-categories-and-move-semantics.md) · [Contents](./README.md#contents) · [24. Smart pointers and ownership](./24-smart-pointers-and-ownership.md) →
