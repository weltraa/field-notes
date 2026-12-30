<a id='top'></a>

## Object lifetime

An object's **lifetime** is the period during which it exists. A name's
scope determines where the name is visible. [Storage duration][storage]
determines how long the underlying storage is available.

[storage]: ./11-scope-linkage-and-storage-duration.md

### Beginning and ending a lifetime

An object's lifetime generally starts once suitable storage is available
and initialization is complete. For a class object it ends when the
destructor call begins. Special rules allow constructors and destructors
to work with the object during these transitions.

Storage can outlast the objects it held. Calling `clear()` on a vector
destroys all elements while retaining capacity. References to those
elements now dangle even if the allocation remains in place.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Temporaries and lifetime extension

A temporary usually dies at the end of the **full-expression** that
created it, often the semicolon ending a statement. Binding a local
`const T&` or `T&&` directly to a temporary extends its lifetime to
match the reference.

```cpp
#include <print>
#include <string>
#include <string_view>

std::string_view view(const std::string& text)
{
    return text;
}

int main()
{
    const std::string& text = std::string{"abc"};
    const auto letters = view(text);
    std::println("{}", letters); // => abc

    std::println("{}", view(std::string{"xyz"})); // => xyz
}
```

The first temporary survives until `text` leaves scope. The second binds
to a reference parameter and survives through the `println` call.
Saving the second view for the next statement would leave it dangling.
A second reference or a view cannot renew a temporary's lifetime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Range-based loops

Temporary objects in a range initializer that would otherwise die at
the end of that initializer persist through the loop <sup>C++23</sup>.
Function parameter objects passed by value are excluded.

```cpp
#include <print>
#include <string>
#include <string_view>

std::string_view letters(const std::string& text)
{
    return text;
}

int main()
{
    int count{};
    for (char ch : letters(std::string{"a.b"})) {
        if (ch != '.') {
            ++count;
        }
    }
    std::println("{}", count); // => 2
}
```

Here the temporary string belongs to the caller. If `letters` accepted
a string by value and returned a view of that parameter, the view would
already dangle before iteration.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Avoiding dangling references

- Return local results by value. A reference to an automatic local
  object or a temporary created in the return statement would dangle.
- Keep the owner alive for every use of a pointer, reference, iterator
  or view. A non-null pointer alone cannot establish lifetime.
- Check invalidation rules after a container changes. Reallocation
  invalidates borrows into the old storage. Erasing a vector element
  invalidates references and iterators at and after that position.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [25. Copy and move semantics](./25-copy-and-move-semantics.md) ·
[Contents](./README.md#contents) ·
[27. Memory management and RAII](./27-memory-management-and-raii.md) →
