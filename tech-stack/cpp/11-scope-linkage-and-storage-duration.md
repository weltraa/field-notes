<a id='top'></a>

## Scope, linkage and storage duration

**Scope** controls where a name is visible. **Linkage** determines
when declarations can denote the same entity. **Storage duration**
describes how long storage is available. An object's **lifetime**
can cover only part of that period.

### Scope

| Scope | Example |
|---|---|
| Block | A counter declared inside `{ ... }` |
| Function parameter | A parameter available throughout a function body |
| Class | A member such as `Point::x` |
| Namespace | A name such as `geometry::area` |

An inner declaration can hide an outer name. This is **shadowing**.
Use distinct names when both values matter to the calculation.

Keep a name in the smallest scope that covers its uses. An index can
live in a `for` statement. A lock in a nested block can be released
before the program starts writing output.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Linkage

Assume first declarations at namespace scope in an ordinary source
file outside a named module.

| Declaration | Meaning |
|---|---|
| `int total();` | External linkage, accessible across translation units |
| `static int total();` | Internal linkage, local to this translation unit |
| `constexpr int limit = 8;` | Internal linkage by default |
| `inline constexpr int limit = 8;` | One shared constant for a header |
| `extern int count;` | Declares an external variable without defining it |

An ordinary namespace-scope non-volatile `const` variable has internal
linkage by default. A shared `inline` variable <sup>C++17</sup> can
have equivalent [definitions](./02-compilation-and-linking.md) in
several translation units and still denote one entity.

A local variable defined inside a function usually has **no linkage**,
including a block-scope `static` variable. A name attached to a
[named module](./47-modules.md) can have **module linkage**
<sup>C++20</sup>, allowing declarations in units of the same module
to denote the same entity.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Storage duration

| Duration | Example | How long is storage available? |
|---|---|---|
| Automatic | Ordinary block variable | Until we leave the block |
| Static | Namespace variable or local `static` | Program execution |
| Thread | `thread_local` <sup>C++11</sup> | Lifetime of the thread |
| Dynamic | An allocation owned by a vector | Until deallocation |

A pointer variable and the object it points to can have different
storage durations. A local vector, for instance, has automatic storage
duration while its allocated element storage is dynamic.

An object's [lifetime](./26-object-lifetime.md) generally starts when
it has suitable storage and initialization is complete. A vector's
`clear()` ends the lifetimes of its elements while retaining capacity.
Existing references to those elements are invalid.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Local state and `static`

Give independent sequences their own state. Each `Counter` begins
at zero and updates only its own `value`.

```cpp
#include <print>

struct Counter {
    unsigned value{};

    unsigned next()
    {
        return ++value;
    }
};

int main()
{
    Counter first;
    Counter second;

    std::println("{}", first.next());  // => 1
    std::println("{}", first.next());  // => 2
    std::println("{}", second.next()); // => 1
}
```

A block-scope `static unsigned value{};` inside `next` would share a
single counter across all calls and instances. A singleton would
also hide the dependency on shared state. When several functions
need the same counter, create it in the caller and pass `Counter&`.

A local static can undergo static initialization before execution
reaches the declaration. If it needs dynamic initialization, the
first execution that reaches the declaration performs it. Concurrent
callers wait for completion <sup>C++11</sup>. If initialization throws,
a later call retries.

That protection covers initialization. Later concurrent writes
still need [synchronization](./50-concurrency-and-multithreading.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [10. Functions and overloading](./10-functions-and-overloading.md) ·
[Contents](./README.md#contents) ·
[12. Namespaces](./12-namespaces.md) →
