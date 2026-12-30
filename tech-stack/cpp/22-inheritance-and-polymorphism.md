<a id='top'></a>

## Inheritance and polymorphism

**Public inheritance** <sup>C++98</sup> lets a derived object stand in for
a base object. **Runtime polymorphism** lets a call through the base
interface select an implementation according to the object's actual type.

### A common interface

A `virtual` function supports dynamic dispatch. The `= 0` on `accepts`
makes it pure virtual. `Filter` is an abstract class, so callers must
supply a concrete implementation.

```cpp
#include <print>

class Filter {
public:
    virtual ~Filter() = default;
    virtual bool accepts(int n) const = 0;
};

class Even final : public Filter {
public:
    bool accepts(int n) const override
    {
        return n % 2 == 0;
    }
};

class Positive final : public Filter {
public:
    bool accepts(int n) const override
    {
        return n > 0;
    }
};

void test(const Filter& filter)
{
    std::println("{}", filter.accepts(-2));
}

int main()
{
    const Even even;
    const Positive positive;
    test(even);     // => true
    test(positive); // => false
}
```

`override` <sup>C++11</sup> asks the compiler to verify the override.
Omitting the trailing `const` would cause an error. `final` <sup>C++11</sup>
on a class prevents further derivation. On a virtual function it
prevents further overrides.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Substitution

The **Liskov substitution principle** requires each implementation to
honor the base class contract. Suppose `accepts` promises an answer for
every integer without changing external state. A filter that throws on
negative input breaks that promise even if its signature matches.

Passing a filter to `test` is **dependency injection**. A test can supply
a stub with a fixed answer. Put optional behavior in a separate interface
when only some filters support it. Adding a new pure virtual operation
would otherwise make existing implementations abstract until updated.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Preserving the actual type

In `test`, the expression `filter` has static type `const Filter`. The
dynamic type depends on the object passed in. A pointer or reference
preserves access to the derived object. Passing a concrete base by value
copies only its base part, a loss called **slicing**.

Compilers often implement dispatch with a pointer to a table of functions.
The layout is implementation-specific. When the compiler can prove the
dynamic type, it may replace the indirect call with a direct one. Virtual
dispatch itself requires no dynamic allocation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Destruction through a base

A public virtual destructor lets a `std::unique_ptr<Filter>` destroy a
derived object through ordinary base-class deletion. Destruction starts
with the derived class and continues through the base.

Inside a base constructor or destructor, virtual calls on the object
use the implementation for the class under construction or destruction.
A virtual call to the pure virtual `accepts` on `this` in `Filter`'s
constructor or destructor has undefined behavior. Defer work that needs
the fully initialized derived object.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a design

Use virtual functions when new implementations must fit a stable
interface. For a closed set of alternatives, consider
[`std::variant`](./41-optional-variant-and-any.md). When the choice is
known at compilation, a [constrained template](./30-concepts-and-constraints.md)
can express the required operations.

If a component simply uses another, prefer composition. In a tight loop,
measure the cost of accessing scattered objects as well as dispatch.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [21. Encapsulation and access control][previous] ·
[Contents](./README.md#contents) ·
[23. Operator overloading](./23-operator-overloading.md) →

[previous]: ./21-encapsulation-and-access-control.md
