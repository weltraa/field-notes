<a id="readme-top"></a>

## Structs and methods

A shelf has a name and a number of free slots. Giving the fields
names lets us tell which number we are changing at the call site.

### Defining a record

`shelves.rs`

```rust
#[derive(Debug)]
struct Shelf {
    name: String,
    free: u32,
}

fn main() {
    let name = String::from("West");
    let mut shelf = Shelf { name, free: 6 };
    shelf.free -= 1;
    let counted = Shelf { free: 4, ..shelf };
    println!("{} has {} free", counted.name, counted.free); // => West has 4 free
    println!("Earlier count: {}", shelf.free); // => Earlier count: 5
}
```

- `Shelf` is a type. `Shelf { ... }` constructs a value.
  The shorthand `name` means `name: name`.
- `mut` applies to the binding. We don't declare individual
  fields mutable.
- `..shelf` fills the missing fields from the previous record.
  It moves `name` and leaves `shelf.free` available. See
  [partial moves](./9-ownership-and-move-semantics.md#moving-part-of-a-value).
- `#[derive(Debug)]` asks the compiler to generate a formatting
  implementation for diagnostics such as `println!("{counted:?}")`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Adding methods

We want a failed reservation to leave the count alone. Put the
check and the change in one operation.

`reservation.rs`

```rust
struct Shelf {
    free: u32,
}

impl Shelf {
    fn new(slots: u32) -> Self {
        Self { free: slots }
    }

    fn free(&self) -> u32 {
        self.free
    }

    fn reserve(&mut self, slots: u32) -> bool {
        let Some(left) = self.free.checked_sub(slots) else {
            return false;
        };
        self.free = left;
        true
    }
}

fn main() {
    let mut shelf = Shelf::new(6);
    println!("{}", shelf.reserve(4)); // => true
    println!("{}", shelf.reserve(3)); // => false
    println!("{}", shelf.free()); // => 2
}
```

`Self` names the implementing type. `self` is the value or
reference supplied by a method call. `shelf.reserve(4)` borrows
the shelf much as `Shelf::reserve(&mut shelf, 4)` would.

| First parameter | Use it to |
|---|---|
| No receiver | Construct a value with an associated function such as `Shelf::new`. |
| `&self` | Read the current state. |
| `&mut self` | Update the same value. |
| `self` | Consume the value, perhaps to return its contents. |

`new` is a convention. To enforce an invariant outside the
defining [module](./29-modules-and-crates.md), make the fields private and expose only
operations that preserve it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Giving a value a distinct type

`units.rs`

```rust
struct Cents(u32);
struct Cups(u16);

fn charge(price: Cents, quantity: Cups) -> u64 {
    u64::from(price.0) * u64::from(quantity.0)
}

fn main() {
    println!("{}", charge(Cents(125), Cups(2))); // => 250
}
```

A tuple struct gives its positions numbers. A one-field wrapper
like `Cents` is a **newtype**. An alias like `type Cents = u32;`
would let us pass any `u32`, including a distance.
A unit struct such as `struct Pickup;` needs no fields and can
still implement a [trait](./22-traits-and-bounds.md).

<details>
<summary><strong>Under the hood</strong> · How much space does a wrapper add?</summary>

A wrapper around a number needs no separate allocation. For a
specific layout and calling convention compatible with its single
nontrivial field, see [`repr(transparent)`](./38-foreign-function-interfaces.md). Default Rust
layout alone doesn't promise that ABI.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [14. Strings and UTF-8](./14-strings-and-utf-8.md) · [Contents](./README.md#contents) · [16. Enums and pattern matching](./16-enums-and-pattern-matching.md) →
