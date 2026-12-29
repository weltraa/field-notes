<a id="readme-top"></a>

## Trait objects and dispatch

A delivery fee can depend on which service the customer picked.
Sometimes we know the service type at compile time. Other times
we want a list containing different implementations.

### Choosing a form

| Form | Who chooses the concrete type? | How does the call work? |
|---|---|---|
| `fn fee<T: Delivery>(x: &T)` | The caller | Static dispatch for a concrete `T` |
| `fn fee(x: &impl Delivery)` | The caller | Generic shorthand |
| `fn pickup() -> impl Delivery` | The function | One hidden concrete return type per generic instantiation |
| `fn fee(x: &dyn Delivery)` | The caller supplies any compatible implementation | Dynamic dispatch through a borrowed trait object |
| `Box<dyn Delivery>` | A runtime choice can be stored and owned | Dynamic dispatch plus owned storage |

Use an [enum](./16-enums-and-pattern-matching.md) if we own a closed list of cases and want
exhaustive matching. Use a trait when other types can implement
the operation without editing that list.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Calling different implementations

`delivery.rs`

```rust
trait Delivery {
    fn fee(&self) -> u32;
}

struct Pickup;
struct Courier(u32);

impl Delivery for Pickup {
    fn fee(&self) -> u32 {
        0
    }
}

impl Delivery for Courier {
    fn fee(&self) -> u32 {
        self.0
    }
}

fn choose(express: bool) -> Box<dyn Delivery> {
    if express {
        Box::new(Courier(250))
    } else {
        Box::new(Pickup)
    }
}

fn main() {
    let local = Pickup;
    let bike = Courier(125);
    let options: [&dyn Delivery; 2] = [&local, &bike];
    println!("{} or {}", options[0].fee(), options[1].fee()); // => 0 or 125
    let express = choose(true);
    println!("{}", express.fee()); // => 250
}
```

`options` borrows two existing values without allocating.
`choose` has to return something the caller can keep. Returning
`impl Delivery` directly from two branches with different
concrete types would fail. A box gives both branches the same
outer type. Boxing a zero-sized `Pickup` needs no heap storage.

<details>
<summary><strong>Under the hood</strong> · What does an indirect call cost?</summary>

A pointer to a trait object carries a data pointer and metadata
for a **vtable**. The table supplies operations for the concrete
type. Looking up the method usually involves an indirect call and
can limit inlining. The compiler may recover the concrete target.
Neither a specific vtable layout nor a fixed slowdown is promised.

[Generic code](./21-generics.md) can specialize each call. Sharing a single
body that takes `&dyn Delivery` can reduce generated code size.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a trait

A **dyn-compatible** trait can serve as the base of a trait
object. Older documentation calls this *object safety*.

- The trait can't require `Self: Sized`. Its supertraits must
  also be dyn compatible.
- Dispatchable methods need a supported receiver such as `&self`,
  `&mut self` or `self: Box<Self>`. They can't have type parameters,
  return bare `Self` or return an opaque `impl Trait`.
- An `async fn` method has a hidden future type. It can't be
  dispatched directly this way. A method can explicitly return a
  [boxed future](./36-futures-and-async-await.md) if dynamic dispatch is needed.
- Keep constructors or generic helpers off the object with a
  method-level `where Self: Sized`. Associated constants and
  generic associated types can also prevent dyn compatibility.

Ordinary associated types can be specified, as in
`&mut dyn Iterator<Item = u8>`. See the full
[Reference rules](https://doc.rust-lang.org/stable/reference/items/traits.html#dyn-compatibility).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping a borrowed implementation

`Box<dyn Delivery>` in the return type above defaults to a
`'static` object bound. To store a service that borrows a price
list for `'a`, return `Box<dyn Delivery + 'a>`. The box owns the
service while the caller keeps its borrowed data valid.

For a value that must move to another thread, include the required
[auto traits](./35-shared-state-send-and-sync.md), for example `Box<dyn Delivery + Send>`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [23. Standard traits and conversions](./23-standard-traits-and-conversions.md) · [Contents](./README.md#contents) · [25. Closures and function pointers](./25-closures-and-function-pointers.md) →
