<a id="readme-top"></a>

## Scope, linkage and storage duration

A name can disappear from view while its object stays alive.
Consider three questions when deciding where to put a variable.

| Question | Concept |
|---|---|
| Where can I use the name? | Scope |
| Can different declarations denote the same entity? | Linkage |
| How long does the storage remain available? | Storage duration |

### Scope

| Scope | Example |
|---|---|
| Block | A local counter declared inside `{ ... }`. |
| Function parameter | A parameter available throughout the function body. |
| Class | A member such as `Order::total`. |
| Namespace | A name such as `shop::price`. |

An inner declaration can hide an outer name. This is **shadowing**.
Different names like `unit_price` and `sale_price` let us use both
values in one expression without confusion.

Use the smallest scope that covers the work. A loop index can live
in the `for` statement. A lock in a nested block can be released
before we print the result.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Linkage

Suppose these declarations appear at namespace scope in an ordinary
source file outside a named module.

| Declaration | Meaning |
|---|---|
| `int total();` | A function with external linkage. Other translation units can refer to it. |
| `static int total();` | A function with internal linkage, local to this translation unit. |
| `constexpr int capacity = 6;` | A constant with internal linkage by default here. |
| `inline constexpr int capacity = 6;` | A shared constant suitable for a header. Identical definitions can denote one entity. |
| `extern int count;` | Declare a variable defined elsewhere, assuming no previous declaration. |

A local variable inside a function normally has **no linkage**.
A name attached to a named module can also have module linkage.
See [headers and modules](./40-preprocessor-headers-and-modules.md)
for how to share declarations across files.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Storage duration

| Duration | Typical example | Storage lasts… |
|---|---|---|
| Automatic | An ordinary local variable | Until we leave its block. |
| Static | A namespace variable or local `static` | For the program's execution. |
| Thread | A `thread_local` variable | For the lifetime of its thread. |
| Dynamic | Storage acquired by a growing vector | Until the owner releases that allocation. |

The **lifetime** of an object is the period when the object exists
in its storage. A vector can keep an allocation after `clear()`,
but the elements have been destroyed. References to those elements
are no longer usable.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Local state and `static`

Two counters at a shop need their own ticket sequences. Give each
one its own state and make the dependency visible at the call site.

`ticket_desks.cpp`

```cpp
#include <print>

struct Desk {
    int last_ticket{};

    int issue()
    {
        return ++last_ticket;
    }
};

int main()
{
    Desk front;
    Desk pickup;

    std::println("{}", front.issue());  // => 1
    std::println("{}", front.issue());  // => 2
    std::println("{}", pickup.issue()); // => 1
}
```

Each `Desk` starts at zero. If we put `static int last_ticket{};`
inside `issue` instead, all desks would share one counter. Keeping a
separate object per desk also lets a test start with fresh state.

A **singleton** would give the whole program access to one desk.
That hides a dependency and makes two independent sequences hard
to represent. If several functions really do share one desk,
create it in the caller and pass a `Desk&` to each function.

<details>
<summary><strong>Under the hood</strong> · When does a local static get initialized?</summary>

A local static can be initialized before execution reaches its
declaration. When it needs dynamic initialization, the first call
that reaches the declaration performs it. Concurrent callers wait
for completion. That protection covers initialization. Later writes
to a shared counter still need [synchronization](./43-concurrency-and-multithreading.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. Functions and overloading](./10-functions-and-overloading.md) · [Contents](./README.md#contents) · [12. Namespaces](./12-namespaces.md) →
