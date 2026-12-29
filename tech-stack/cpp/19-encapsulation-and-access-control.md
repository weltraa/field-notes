<a id="readme-top"></a>

## Encapsulation and access control

A workshop has a fixed number of seats. We can accept a reservation
only if enough seats remain. The rule **booked seats never exceed
capacity** is an *invariant*. It must hold after construction and
after every public operation.

### Protecting a rule

Give callers an operation that makes sense for the workshop.
The class keeps the check and the update together.

`workshop.cpp`

```cpp
#include <print>

class Workshop {
public:
    explicit Workshop(unsigned capacity) : capacity_{capacity} {}

    unsigned seats_left() const
    {
        return capacity_ - booked_;
    }

    [[nodiscard]] bool reserve(unsigned seats)
    {
        if (seats == 0 || seats > seats_left()) {
            return false;
        }
        booked_ += seats;
        return true;
    }

private:
    unsigned capacity_;
    unsigned booked_{};
};

int main()
{
    Workshop workshop{10};

    std::println("{}", workshop.reserve(7)); // => true
    std::println("{}", workshop.reserve(5)); // => false
    std::println("{}", workshop.seats_left()); // => 3
}
```

The second request fails before it changes anything.
`[[nodiscard]]` asks the compiler to warn if a caller ignores the
result. We can use that result to offer a different session.

**Why avoid `set_booked`?** A setter that accepts any number would
make every caller responsible for the invariant. If all combinations
of fields are fine, a simple [record](./17-structures-and-classes.md)
can expose them directly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Testing the public contract

Start with the promise we make to a customer. A group can reserve
all the seats it requested in one booking. If the request fails,
the number of available seats stays the same.

Run these calls in order on **one** `Workshop{10}`.

| Call | Result | `seats_left()` afterwards |
|---|---|---|
| `reserve(7)` | `true` | 3 |
| `reserve(5)` | `false` | 3 |
| `reserve(0)` | `false` | 3 |
| `reserve(3)` | `true` | 0 |
| `reserve(1)` | `false` | 0 |

Checking the next successful booking catches a bug that checking
`false` alone would miss. These tests still work if we replace
the counter with a list of reservations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing who has access

| Specifier | Who can use a member directly? |
|---|---|
| `public` | Anyone with access to the object or type. |
| `private` | Members and friends of this class. |
| `protected` | Members and friends, plus derived classes and their friends with restrictions on the object used for access. |

A `friend` declaration grants a particular function or class access
to the internals. For example, a nonmember
[binary operator](./21-operator-overloading.md) can be a friend
when it needs private data from both operands.

Prefer private storage and a small set of operations. Exposing a
writable reference to `booked_` would let a caller bypass `reserve`
even though the field itself is private.

**Does every helper need access?** A free function such as
`bool is_full(const Workshop& w) { return w.seats_left() == 0; }`
uses the public interface. It can live with the booking screen
that needs it, and the workshop keeps one definition of availability.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Separating queries from updates

`seats_left() const` can be called on a `const Workshop&`. It answers
a question using the current values. `reserve` changes the object,
so it needs a writable workshop.

| When we need… | A useful interface |
|---|---|
| A read-only calculation | A `const` member function or a free function taking `const Workshop&` |
| An update that can fail | An operation that checks first and reports its result |
| An independent snapshot | Return a value, such as the number of remaining seats |

<details>
<summary><strong>Under the hood</strong> · Why compare with the remaining seats?</summary>

Checking `booked_ + seats > capacity_` first could wrap the unsigned
sum for a very large request. Our invariant makes the subtraction
`capacity_ - booked_` safe. Once the request fits in that difference,
the addition also fits. These checks take constant time and require
no extra storage.

</details>

Access control is checked at compile time. It doesn't lock the
workshop. Sharing one mutable instance between threads also needs
[synchronization](./43-concurrency-and-multithreading.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [18. Constructors and destructors](./18-constructors-and-destructors.md) · [Contents](./README.md#contents) · [20. Inheritance and polymorphism](./20-inheritance-and-polymorphism.md) →
