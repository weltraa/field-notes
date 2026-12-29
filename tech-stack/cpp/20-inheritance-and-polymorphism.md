<a id="readme-top"></a>

## Inheritance and polymorphism

**Public inheritance** lets a derived object stand in for a base
object. **Polymorphism** lets the same call do different work
depending on the object we supply.

### A common interface

Our checkout offers two ways to receive an order. The caller needs
the fee in cents. Each delivery method knows how to calculate it.

`delivery_fee.cpp`

```cpp
#include <print>

class Delivery {
public:
    virtual ~Delivery() = default;
    virtual int fee() const = 0;
};

class Pickup final : public Delivery {
public:
    int fee() const override
    {
        return 0;
    }
};

class Courier final : public Delivery {
public:
    int fee() const override
    {
        return 350;
    }
};

void print_fee(const Delivery& method)
{
    std::println("{}", method.fee());
}

int main()
{
    const Pickup pickup;
    const Courier courier;

    print_fee(pickup);  // => 0
    print_fee(courier); // => 350
}
```

| Spelling | Meaning |
|---|---|
| `public Delivery` | A caller can use the derived object through the base interface. |
| `virtual` | Select an implementation according to the object's actual type. |
| `= 0` | Declare a pure virtual function. `Delivery` is abstract and cannot be instantiated. |
| `override` | Have the compiler check that this function overrides a base function. |
| `final` | On a class, prevent further derivation. On a virtual function, prevent further overrides. |

If we omit the trailing `const` on `Courier::fee`, the signatures
no longer match. `override` turns that mistake into a compile error.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Adding a delivery method

Suppose checkout promises that `fee()` returns a nonnegative amount
in cents and that asking for a price never places an order. A new
`Locker` can charge 150 cents. Returning `-1` for a full locker
would break that promise even though the override compiles.

This is the **Liskov substitution principle**. Every implementation
must honor the promises that callers rely on. If availability can
change, give checkout a way to handle a
[failed quote](./37-error-handling-exceptions-and-expected.md)
before using the price.

Passing a `const Delivery&` also lets a test supply a **stub** that
always quotes 150 cents. We can verify the order total without
contacting a locker service. The caller supplies the dependency,
a technique called **dependency injection**.

**What if only couriers support tracking?** Adding a pure virtual
`tracking_number()` to `Delivery` would force every existing
concrete class to implement it or become abstract. A separate
tracking interface lets couriers offer that operation while
`Pickup` and the test stub keep their original contract.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Preserving the actual type

The parameter `method` is a reference to `const Delivery`. Inside
`print_fee`, the expression `method` has **static type** `const Delivery`.
The **dynamic type** of the object depends on whether we passed
the pickup or the courier.

A reference or pointer keeps access to the complete derived object.
For a concrete base class, taking the base by value would copy only
the base part. This is called **slicing**. The resulting object
would have the base type even if the original was derived.

<details>
<summary><strong>Under the hood</strong> · How can a call find the right implementation?</summary>

A common implementation stores a pointer in each polymorphic object
to a table of functions. A virtual call can look up the function in
that table and call it indirectly. The layout is implementation-specific.

When the compiler can prove which function will run, it can replace
the indirect call with a direct one and potentially inline the body.
Virtual dispatch itself requires no heap allocation.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Destruction through a base

A public virtual destructor lets an owning pointer such as
`std::unique_ptr<Delivery>` correctly destroy a `Courier` through
the usual base-class deletion. The derived destructor runs first,
then the base destructor.

Inside a base constructor or destructor, virtual calls on the object
use the implementation for the class currently being constructed or
destroyed. Keep work that requires a fully initialized derived object
outside those calls.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a design

| When we need… | Consider |
|---|---|
| New implementations behind a stable interface | A virtual function and a base reference |
| A known, closed set of alternatives | [`std::variant`](./36-optional-variant-and-any.md) and `std::visit` |
| A choice known at compilation | A [constrained template](./26-concepts-and-constraints.md) |
| One component that uses another | Composition, such as an order containing a shipping address |

For a pricing loop over many orders, measure the cost of accessing
the objects as well as making the calls. Following pointers to
scattered allocations can matter more than the choice of dispatch.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [19. Encapsulation and access control](./19-encapsulation-and-access-control.md) · [Contents](./README.md#contents) · [21. Operator overloading](./21-operator-overloading.md) →
