<a id="readme-top"></a>

## Constructors and destructors

A **constructor** establishes the initial state of an object.
A **destructor** runs when its lifetime ends in the usual ways,
such as leaving a local scope. Often the members already know how
to do both jobs.

### Choosing a starting state

A new shopping basket can start empty. A shelf label needs a product
name before we can use it. We can express that difference in the
types themselves.

`shelf.cpp`

```cpp
#include <format>
#include <print>
#include <stdexcept>
#include <string>
#include <utility>

struct Basket {
    unsigned items{};
    bool reusable_bag{false};
};

class ShelfLabel {
public:
    explicit ShelfLabel(std::string product, unsigned aisle = 1)
        : product_{std::move(product)}, aisle_{aisle}
    {
        if (product_.empty() || aisle_ == 0) {
            throw std::invalid_argument{"Missing product or aisle"};
        }
    }

    std::string caption() const
    {
        return std::format("{} in aisle {}", product_, aisle_);
    }

private:
    std::string product_;
    unsigned aisle_;
};

int main()
{
    const Basket basket{};
    const ShelfLabel label{"Tea"};

    std::println("{}", basket.items);    // => 0
    std::println("{}", label.caption()); // => Tea in aisle 1
}
```

- **Default member initializers** give `Basket` its starting values.
  We don't need a constructor just to repeat them.
- `explicit` permits `ShelfLabel{product}` and prevents an implicit
  conversion from a `std::string` when a label is expected.
- The constructor takes ownership of its own product name.
  [`std::move`](./22-value-categories-and-move-semantics.md) lets
  the member reuse the parameter's storage when possible.
- A missing name or a zero aisle prevents construction. No caller
  receives a half-initialized label.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Initialization order

The list after the constructor's `:` initializes members directly.
Assigning `product_` inside the body instead would first construct
an empty string, then assign it a different value.

| Step | What happens? |
|---|---|
| 1 | Construct virtual bases, then direct nonvirtual bases. |
| 2 | Initialize data members in **declaration order**. |
| 3 | Run the constructor body. |

Write the initializer list in the same order as the declarations.
If `width_` depends on `product_.size()`, declare `product_` first.
Reordering the initializer list alone won't fix the dependency.

A constructor's explicit initializer for a member replaces that
member's default initializer. To reuse another constructor of the
same class, we can delegate to it as the only entry in the list.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Destruction and cleanup

Local objects in a block are destroyed in reverse construction
order. For a class object, the destructor body runs before its
members and then its bases are destroyed in reverse order.

<details>
<summary><strong>Under the hood</strong> · Who cleans up a failed constructor?</summary>

Suppose the product is valid but the aisle is zero. The string
`product_` has already been constructed. When the constructor throws,
C++ destroys the completed members and bases. The label itself
never finished construction, so its own destructor doesn't run.

</details>

Let a member own each resource from the moment we acquire it.
Keep destructors safe to run during error handling. If an operation
such as saving a file can fail, provide a way to check it explicitly
before cleanup.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The rule of zero

A `ShelfLabel` needs no custom destructor, copy operation or move
operation. Its members already implement those operations correctly.
This is the **rule of zero**.

A user-declared destructor, even `~ShelfLabel() = default;`, prevents
automatic declaration of the move constructor and move assignment
operator. A copy can then happen where we expected a move. When a
type really needs custom resource management, consider all five
operations together and define, default or delete them deliberately.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [17. Structures and classes](./17-structures-and-classes.md) · [Contents](./README.md#contents) · [19. Encapsulation and access control](./19-encapsulation-and-access-control.md) →
