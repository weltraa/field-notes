<a id="readme-top"></a>

## Smart pointers and ownership

**Who should decide when this object is destroyed?** Start with
a value. When we need a separately managed lifetime, the smart
pointers in `<memory>` express three different relationships.

### Choosing a pointer

| Type | Meaning | What does copying it do? |
|---|---|---|
| `std::unique_ptr<T>` | One owner | Copying is disabled. Moving transfers ownership. |
| `std::shared_ptr<T>` | Multiple owners can keep the object alive | Adds another owner of the same object. |
| `std::weak_ptr<T>` | Observe a shared object that may expire | Adds an observer without extending the object's lifetime. |
| `T*` | By convention, optional borrowed access | Copies an address. |
| `T&` | Borrow an object that must exist | Binding a second reference refers to the same object. |

If a function just reads an object, `const T&` works regardless of
how the caller owns it. Accept a smart pointer as a parameter when
ownership itself is part of the operation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Transferring sole ownership

`auto job = std::make_unique<Job>();` builds a `Job` and immediately
gives us its owner. We can pass `*job` to a function that borrows
the job, or `std::move(job)` to one that takes ownership by value.

| Operation | Effect on a `std::unique_ptr` named `job` |
|---|---|
| `if (job)` | Check that it has a pointer before dereferencing it. |
| `job.get()` | Borrow the pointer. |
| `auto next = std::move(job);` | Transfer ownership to `next`. Here `job` becomes empty. |
| `job.reset()` | Dispose of the current object, if any, and become empty. |
| `job.release()` | Give up ownership and return the raw pointer without destroying the object. |

Reserve `release` for a carefully wrapped interface that explicitly
takes ownership. Ignoring the result may leak the resource.
A unique pointer with its usual deleter needs no reference counter.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing an implementation at runtime

A **factory** is a function that creates an object. Suppose a
customer chooses [delivery](./20-inheritance-and-polymorphism.md)
at checkout. Define `Delivery` in the public header. A factory
can keep the concrete classes in its source file.

| Where | What we write |
|---|---|
| Public header | `enum class Mode { pickup, courier };` and `std::unique_ptr<Delivery> make_delivery(Mode mode);` |
| Factory's courier branch | `return std::make_unique<Courier>();` |
| Checkout | `const auto method = make_delivery(choice);` followed by `print_fee(*method);` |

Here the factory promises a nonempty owner on success and throws
for an unsupported mode. `Delivery` has a public virtual destructor,
so the owner can destroy either implementation. When we already
know we need a pickup for one call, a local `Pickup` avoids the
separate allocation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sharing a read-only snapshot

Suppose checkout and the receipt printer share a catalog. When
we publish a replacement, the printer can finish its work using
the version it started with.

`catalog_snapshot.cpp`

```cpp
#include <memory>
#include <print>
#include <string>

int main()
{
    auto current = std::make_shared<const std::string>("Spring menu");
    const std::weak_ptr<const std::string> previous{current};

    {
        const auto printer = current;
        current = std::make_shared<const std::string>("Summer menu");

        std::println("{}", *printer); // => Spring menu
        std::println("{}", *current); // => Summer menu
    }

    if (const auto menu = previous.lock()) {
        std::println("Archived menu available");
    } else {
        std::println("Archive expired"); // => Archive expired
    }
}
```

`printer` owns a share of the original string. Leaving its block
removes the last strong owner of that string. `previous.lock()`
tries to acquire a temporary strong owner. It returns an empty
`shared_ptr` here. Use that operation directly when we need to
test and acquire ownership together.

**Where does `const` go?** `shared_ptr<const T>` gives read-only
access to `T`. A `const shared_ptr<T>` prevents reseating that
particular handle but still allows changes to `T`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The cost of sharing

<details>
<summary><strong>Under the hood</strong> · What survives the last owner?</summary>

A shared ownership group has a **control block** that tracks owners
and observers. The last strong owner triggers destruction of the
managed object. Weak observers can keep the control block alive.
`make_shared` typically combines the object and control block in
one allocation. In that case the allocation can remain until the
last weak observer is gone.

</details>

Copying a `shared_ptr` can involve synchronized reference-count
updates. This protects ownership bookkeeping. Concurrent changes
to the object itself still need [synchronization](./43-concurrency-and-multithreading.md).

**Watch for cycles.** If a parent owns its children and each child
also owns the parent, those links can keep the whole group alive.
Use `weak_ptr` for a link back to a shared parent when that link
should only observe it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [23. Memory management and RAII](./23-memory-management-and-raii.md) · [Contents](./README.md#contents) · [25. Templates and generic programming](./25-templates-and-generic-programming.md) →
