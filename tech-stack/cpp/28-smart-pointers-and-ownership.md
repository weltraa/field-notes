<a id='top'></a>

## Smart pointers and ownership

Start with a value. When an object needs a separately managed lifetime,
the smart pointers in `<memory>` make ownership part of the type.

### Choosing a pointer

| Type | Relationship to the object |
|---|---|
| `T&` | Borrow an object that must exist. |
| `T*` | Borrow an object that may be absent. |
| `std::unique_ptr<T>` <sup>C++11</sup> | Own it exclusively. |
| `std::shared_ptr<T>` <sup>C++11</sup> | Share responsibility for it. |
| `std::weak_ptr<T>` <sup>C++11</sup> | Observe a shared object. |

Use `const T&` to read an existing object regardless of how the caller
owns it. Accept a smart pointer by value when the function takes or
shares ownership. A raw pointer alone carries no release convention.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Transferring sole ownership

`std::make_unique` <sup>C++14</sup> constructs an object and returns its
owner. Copying a `unique_ptr` is disabled. Moving it transfers ownership
and leaves the source empty.

```cpp
#include <memory>
#include <print>
#include <utility>

int main()
{
    auto first = std::make_unique<int>(42);
    auto next = std::move(first);

    std::println("{}", first == nullptr); // => true
    std::println("{}", *next);            // => 42
    next.reset();
    std::println("{}", next == nullptr);  // => true
}
```

| Operation | Effect on a unique owner `p` |
|---|---|
| `if (p)` | Check for a non-null pointer before dereferencing. |
| `p.get()` | Borrow the pointer. |
| `p.reset()` | Dispose of the current object and become empty. |
| `p.release()` | Return the raw pointer and relinquish ownership. |

Reserve `release()` for an interface that takes responsibility for the
resource. Ignoring its result can leak the object. A unique pointer
requires no reference counter.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing an implementation at runtime

A **factory** can expose a [base class](./22-inheritance-and-polymorphism.md)
and keep the concrete classes in its source file. For example, a public
header could declare `std::unique_ptr<Filter> make_filter(Mode mode);`.

The factory can return `std::make_unique<Even>()` or
`std::make_unique<Positive>()` according to the selected mode. Document
whether an unsupported mode throws or returns an empty owner. A public
virtual destructor on `Filter` allows either implementation to be
destroyed through the base pointer. Use a local concrete object when
its type and lifetime are already known.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sharing a read-only snapshot

Copying a `shared_ptr` adds an owner of the same object. A `weak_ptr`
observes it without extending its lifetime. Use `lock()` to acquire a
temporary owner and test the result in one step.

```cpp
#include <memory>
#include <print>
#include <string>

int main()
{
    auto current = std::make_shared<const std::string>("v1");
    const std::weak_ptr<const std::string> previous{current};

    {
        const auto reader = current;
        current = std::make_shared<const std::string>("v2");
        std::println("{} {}", *reader, *current); // => v1 v2
    }

    if (const auto snapshot = previous.lock()) {
        std::println("{}", *snapshot);
    } else {
        std::println("expired"); // => expired
    }
}
```

`reader` keeps the first version alive until the block ends. Then
`previous.lock()` returns an empty owner. A `shared_ptr<const T>` gives
read-only access to `T`. A `const shared_ptr<T>` fixes the handle while
allowing changes to the object.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### The cost of sharing

A **control block** tracks owners and weak observers. The last strong
owner triggers destruction of the managed object. Weak observers can
keep the control block alive. `std::make_shared` <sup>C++11</sup> usually
combines both in one allocation, which can remain reserved until the
last weak observer disappears.

Copy an existing owner to share its control block. Creating a second
owner from `p.get()` can cause double deletion. Break ownership cycles
with a weak link, such as a child's reference back to a shared parent.

Reference counts can require synchronized updates. That protection
covers ownership bookkeeping. Concurrent writes to the object itself
still need [synchronization](./50-concurrency-and-multithreading.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [27. Memory management and RAII](./27-memory-management-and-raii.md) ·
[Contents](./README.md#contents) ·
[29. Templates and generic programming][next] →

[next]: ./29-templates-and-generic-programming.md
