<a id="readme-top"></a>

## Value categories and move semantics

A variable has a type. An **expression** also has a value category.
That category helps decide whether a function can reuse the
resources of an existing object.

### Three everyday categories

Assume `std::string name{"tea"};` and include `<utility>` for
`std::move`.

| Category | Example | How to read it |
|---|---|---|
| lvalue | `name` | Identifies an object we can keep using. |
| xvalue | `std::move(name)` | Identifies an existing object whose resources we offer for reuse. |
| prvalue | `std::string{"tea"}` | Supplies a value that can initialize a result directly. |

**glvalue** groups lvalues and xvalues, which have identity.
**rvalue** groups xvalues and prvalues. These categories describe
expressions. `name` and `std::move(name)` still refer to the same
string.

| Parameter | What can bind to it? |
|---|---|
| `std::string&` | A writable string lvalue |
| `const std::string&` | A string lvalue or rvalue, for reading |
| `std::string&&` | A non-const string rvalue |
| `std::string` | An independent parameter, initialized by copying, moving or direct construction |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping or giving up a value

We need labels for two shelves. We'll keep the first product
name for another task. The second one is ready to hand off.

`shelf_names.cpp`

```cpp
#include <print>
#include <string>
#include <utility>
#include <vector>

int main()
{
    const std::string first{"tea"};
    std::string second{"coffee"};
    std::vector<std::string> labels;
    labels.reserve(2);

    labels.push_back(first);
    labels.push_back(std::move(second));

    std::println("{} {}", first, labels[0]); // => tea tea
    std::println("{}", labels[1]);           // => coffee

    second = "cocoa";
    std::println("{}", second);              // => cocoa
}
```

The first `push_back` copies the name. The second uses the string
move constructor. A moved-from standard string is valid, but its
contents are unspecified. Assigning a new value is fine. Assuming
it became empty would be a mistake.

<details>
<summary><strong>Under the hood</strong> · Does <code>std::move</code> move any characters?</summary>

`std::move` is a cast. The operation selected afterward decides
what to do. A string move can transfer an allocated buffer. A short
string stored inside the object may need its characters copied.
Moving an integer is usually as cheap as copying it.

`std::move(first)` would produce a `const` rvalue here. The usual
string move constructor needs a writable source, so the vector
would copy the string.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Returning a result

| Return from a function producing `T` | What happens? |
|---|---|
| `return T{args};` | A prvalue of the result type constructs the result directly. |
| `return local;` | An eligible named local can be built directly in the result's storage. |
| `return std::move(local);` | The explicit cast prevents that named return value optimization. |

For an ordinary non-const, non-volatile local object of type `T`,
prefer `return local;`. If the compiler skips named return value
optimization (**NRVO**), the move-eligible name in this return
statement is treated as an xvalue. A move can then be selected.

Returning a reference to an ordinary local variable would leave
the caller with a dangling reference. Return a value.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Moving and forwarding

Inside `void store(std::string&& text)`, the expression `text` is
an lvalue because it names the parameter. Use `std::move(text)`
when handing it off for the last time.

A deduced `T&&` in a [function template](./25-templates-and-generic-programming.md)
can be a **forwarding reference**. Use `std::forward<T>(value)`
to keep lvalue arguments as lvalues and rvalue arguments as rvalues.
Forward only at the point where the callee may consume the value.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [21. Operator overloading](./21-operator-overloading.md) · [Contents](./README.md#contents) · [23. Memory management and RAII](./23-memory-management-and-raii.md) →
