<a id="readme-top"></a>

## References and pointers

A **reference** gives us another name for an object. A **pointer**
stores an address and can be empty. Before choosing one, ask who
owns the object, whether it must exist and whether we need to change it.

### Choosing a parameter

| Intent | Parameter | At the call site |
|---|---|---|
| Receive a small value | `int cups` | `serve(count)` |
| Read an existing order | `const Order& order` | `print(order)` |
| Modify an existing order | `Order& order` | `cancel(order)` |
| Read an order if present | `const Order* order` | `inspect(&order)` or `inspect(nullptr)` |
| Borrow several consecutive orders | `std::span<const Order> orders` | `report(orders)` |

A reference needs a valid object. A pointer can be reassigned to
a different object. Use raw pointers and references for **borrowing**.
For an ownership transfer, return a value or a
[smart pointer](./24-smart-pointers-and-ownership.md).

Passing a large read-only object by reference can avoid a copy.
For a small integer, passing by value is straightforward and keeps
the calculation independent of subsequent changes to the caller's
variable.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Taking an address and following it

A shop offers a discount card. No card means the original price
applies. We can express that choice with a nullable pointer.

`discount_card.cpp`

```cpp
#include <print>

struct Card {
    int discount{};
};

[[nodiscard]] constexpr int price(int cents, const Card* card)
{
    if (card == nullptr) {
        return cents;
    }
    return cents - card->discount;
}

int main()
{
    const Card member{25};
    const Card& alias = member;

    std::println("{}", &alias == &member);   // => true
    std::println("{}", price(250, &alias));  // => 225
    std::println("{}", price(250, nullptr)); // => 250
}
```

- `&member` takes the address of the object.
- For a valid pointer `card`, `*card` refers to the card itself.
- `card->discount` is shorthand for `(*card).discount`.
- Checking for `nullptr` handles absence. A non-null pointer can
  still refer to an object whose lifetime has ended.

<details>
<summary><strong>Under the hood</strong> · Can a reference change which object it names?</summary>

Once bound, a reference keeps naming the same object. If `int& a`
refers to `x`, then `a = y;` assigns the value of `y` to `x`.
There is no separate reference object whose address we can request.
Taking `&a` here gives the address of `x`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading `const` in a declaration

Suppose `int count{3};`. Read outward from the name `p`.

| Declaration | Can `p` point elsewhere? | Can we write through `p`? |
|---|---|---|
| `int* p = &count;` | Yes | Yes |
| `const int* p = &count;` | Yes | No |
| `int* const p = &count;` | No | Yes |
| `const int* const p = &count;` | No | No |

With `const int* p`, the original `count` can still change through
its own name. `const` limits what this access path permits.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping a borrow valid

- A reference or pointer to an ordinary local variable dangles when
  its function returns. Return a value if the caller needs to keep it.
- A vector that reallocates invalidates pointers and references to
  its old elements. Acquire fresh ones after the change.
- Binding a local `const Card& card = Card{25};` directly to this
  temporary extends its lifetime to that of the reference. Passing
  a temporary through a reference parameter doesn't extend its
  lifetime for someone who stores that reference.
- For an array, a pointer one past the final element can mark the
  end. Never dereference it. A [span](./14-arrays-and-spans.md)
  carries the element count along with the starting address.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Namespaces](./12-namespaces.md) · [Contents](./README.md#contents) · [14. Arrays and spans](./14-arrays-and-spans.md) →
