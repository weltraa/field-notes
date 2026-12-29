<a id="readme-top"></a>

## Traits and bounds

A shop can charge for a single drink or a whole tray. Checkout
only needs one operation from either value. A **trait** describes
that operation in a form both types can implement.

### Describing behavior

`charge.rs`

```rust
trait Charge {
    fn cents(&self) -> u32;

    fn is_free(&self) -> bool {
        self.cents() == 0
    }
}

struct Drink(u32);

impl Charge for Drink {
    fn cents(&self) -> u32 {
        self.0
    }
}

fn print_price(item: &impl Charge) {
    if item.is_free() {
        println!("Sample");
    } else {
        println!("{} cents", item.cents());
    }
}

fn main() {
    print_price(&Drink(0)); // => Sample
    print_price(&Drink(75)); // => 75 cents
}
```

`cents` is required. `is_free` has a default implementation that
each type may override. `Self` inside the trait refers to the
implementing type. Bring a trait into scope with `use` to call
its methods when it isn't already available.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Requiring operations

`cheaper.rs`

```rust
use std::fmt::Display;

fn print_lower<T>(left: T, right: T)
where
    T: Ord + Display,
{
    println!("{}", left.min(right));
}

fn main() {
    print_lower(50, 25); // => 25
    print_lower("mint", "apple"); // => apple
}
```

| Form | What does it require? |
|---|---|
| `T: Ord + Display` | `T` supports a total order and user-facing formatting. |
| `trait Item: Charge` | Every `Item` must also implement its supertrait `Charge`. |
| `a: impl Charge, b: impl Charge` | Each argument implements `Charge`. Their types can differ. |
| `fn pair<T: Charge>(a: T, b: T)` | Both arguments have the same type `T`. |
| `T: Charge + ?Sized` | Relax the implicit `Sized` bound. We can work through `&T` even if its size varies. |

Use `where` for several bounds or a requirement on an associated
type. Keep the requirements close to the operation that needs them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing an associated type

A dispenser produces one kind of item. The implementation chooses
which kind, and the caller can refer to it as `D::Item`.

`dispenser.rs`

```rust
trait Dispenser {
    type Item;
    fn take(&mut self) -> Option<Self::Item>;
}

struct Tickets(Vec<u32>);

impl Dispenser for Tickets {
    type Item = u32;

    fn take(&mut self) -> Option<Self::Item> {
        self.0.pop()
    }
}

fn next<D: Dispenser>(source: &mut D) -> Option<D::Item> {
    source.take()
}

fn main() {
    let mut tickets = Tickets(vec![3, 2, 1]);
    println!("{:?}", next(&mut tickets)); // => Some(1)
}
```

`D: Dispenser<Item = u32>` asks for a source of numbers.
[`Iterator`](./26-iterators-and-functional-programming.md) uses this pattern. A generic trait like
`From<T>` instead lets the same destination support different
input types through separate implementations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Where an implementation belongs

Rust rejects overlapping implementations. For example, a blanket
`impl<T: Display> Charge for T` would also cover every printable
`Drink`. A separate `Charge` implementation for such a drink
would conflict.

For a trait from another crate, the [orphan rules](https://doc.rust-lang.org/stable/reference/items/implementations.html#orphan-rules)
require a local type in the implementation and restrict where
uncovered type parameters can appear. We can't implement the
standard `Display` trait directly for `Vec<u32>`. Wrap it in a
local [newtype](./15-structs-and-methods.md) and implement `Display` for that wrapper.

If two traits have a method with the same name, specify the
implementation with `<Drink as Charge>::cents(&drink)`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [21. Generics](./21-generics.md) · [Contents](./README.md#contents) · [23. Standard traits and conversions](./23-standard-traits-and-conversions.md) →
