<a id='top'></a>

## Copy and move semantics

A **copy** initializes or updates a destination while preserving the
source value. A **move** <sup>C++11</sup> lets the destination reuse
resources held by the source.

### Keeping or giving up a value

Pass an lvalue to keep using its contents. Use `std::move` when the
operation may take those contents.

```cpp
#include <print>
#include <string>
#include <utility>
#include <vector>

int main()
{
    const std::string first{"alpha"};
    std::string second{"beta"};
    std::vector<std::string> names;
    names.reserve(2);

    names.push_back(first);
    names.push_back(std::move(second));

    std::println("{} {}", first, names[0]); // => alpha alpha
    std::println("{}", names[1]);           // => beta

    second = "gamma";
    std::println("{}", second);              // => gamma
}
```

The first insertion copies the string. The second uses its move
constructor. A moved-from standard string remains valid with unspecified
contents. Assigning a new value is safe. Assuming it is empty is unsafe.

`std::move` is a cast. The selected operation determines the cost. A
string move can transfer a buffer or copy a short string stored inside
the object. Moving an integer costs about as much as copying it.
`std::move(first)` would preserve `const`, so the vector would copy
because the usual string move constructor needs a writable source.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Construction and assignment

| Operation | Typical declaration in `T` |
|---|---|
| Copy construction <sup>C++98</sup> | `T(const T&);` |
| Copy assignment <sup>C++98</sup> | `T& operator=(const T&);` |
| Move construction <sup>C++11</sup> | `T(T&&);` |
| Move assignment <sup>C++11</sup> | `T& operator=(T&&);` |

`T b = a;` constructs `b`. A subsequent `b = a;` assigns an existing
object and must account for resources it already owns. A nonthrowing
move constructor can let a vector move elements during reallocation
while preserving its exception guarantee. Use `noexcept` when the
operation can honor that promise.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Returning a result

**Copy elision** can omit a copy or move by constructing an object in
its final storage. For a function returning a class `T` by value, the
form of the return expression matters.

- `return T{args};` constructs the result directly <sup>C++17</sup>.
  No intermediate copy or move is required.
- `return local;` permits **named return value optimization** (NRVO)
  for an ordinary nonvolatile local object of type `T`. The compiler
  can construct it directly in the caller's result storage.
- `return std::move(local);` prevents NRVO. Prefer `return local;`.

NRVO is optional. A move-eligible name in a return expression is an
xvalue <sup>C++23</sup>, so a move can still be selected. A by-value
parameter can also be moved on return, although it cannot use NRVO.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Moving and forwarding

In `void store(std::string&& text)`, the expression `text` passed to
another function is an lvalue. Use `std::move(text)` for its final
handoff.

A [function template](./29-templates-and-generic-programming.md) taking
a deduced `T&&` can accept both categories through a **forwarding
reference** <sup>C++11</sup>. Use `std::forward<T>` to preserve the
caller's choice.

```cpp
#include <print>
#include <string>
#include <utility>
#include <vector>

template<class T>
void append(std::vector<std::string>& out, T&& value)
{
    out.push_back(std::forward<T>(value));
}

int main()
{
    std::vector<std::string> names;
    std::string name{"red"};
    append(names, name);
    append(names, std::string{"blue"});

    std::println("{} {}", name, names.back()); // => red blue
}
```

For `name`, `T` is `std::string&` and reference collapsing yields an
lvalue reference. For the temporary, `T` is `std::string` and the
parameter is an rvalue reference. Forward only at the point where
the callee may consume the value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Rules of zero, three and five

- The **rule of zero** leaves resource management to members such as
  `std::string` and `std::unique_ptr`. The compiler can supply or disable
  operations according to their capabilities.
- The **rule of three** groups the destructor, copy constructor and copy
  assignment operator. If one needs custom behavior, review all three.
  Copying a raw owning pointer can lead to a double release.
- The **rule of five** includes the move constructor and move assignment
  operator. Define, default or delete each operation deliberately.

A user-declared destructor, even `~T() = default;`, suppresses implicit
declaration of both move operations. An rvalue may then be copied.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [24. Value categories](./24-value-categories.md) ·
[Contents](./README.md#contents) ·
[26. Object lifetime](./26-object-lifetime.md) →
