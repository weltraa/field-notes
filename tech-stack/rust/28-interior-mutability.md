<a id="readme-top"></a>

## Interior mutability

A catalog lets us look up a price through `&self`. We'd also like
to count those lookups. **Interior mutability** lets part of a
value change through a shared reference under a specific set of
rules.

### Choosing a cell

| Type | How do we access the value? | Suitable for shared access across threads? |
|---|---|---|
| `Cell<T>` | Copy out or replace a whole value. | No |
| `RefCell<T>` | Borrow at runtime through guards. | No |
| `OnceCell<T>` | Fill an empty cell once through shared access. | No |
| `OnceLock<T>` | Coordinate one-time initialization. | Yes, with suitable `T` |
| `LazyLock<T>` | Run a stored initializer on first access. | Yes, with suitable bounds |
| `Mutex<T>` | Acquire exclusive access with a lock. | Yes, for `T: Send` |

Use ordinary `&mut T` when we already have exclusive access.
It catches conflicts at compile time and needs no runtime borrow
counter.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Updating a count

`lookups.rs`

```rust
use std::cell::Cell;

struct Catalog {
    price: u32,
    hits: Cell<u64>,
}

impl Catalog {
    fn price(&self) -> u32 {
        self.hits.set(self.hits.get() + 1);
        self.price
    }
}

fn main() {
    let catalog = Catalog {
        price: 75,
        hits: Cell::new(0),
    };
    println!("{} {}", catalog.price(), catalog.price()); // => 75 75
    println!("{} lookups", catalog.hits.get()); // => 2 lookups
}
```

`get` needs `T: Copy`. `replace` also works for non-`Copy`
values because it puts a new value in the cell before returning
the old one. We don't get a shared borrow of the inner value
that could outlive its replacement.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking borrows at runtime

`shared_list.rs`

```rust
use std::cell::RefCell;
use std::rc::Rc;

fn main() {
    let list = Rc::new(RefCell::new(vec!["tea"]));
    let editor = Rc::clone(&list);
    {
        let view = list.borrow();
        println!("{}", view.len()); // => 1
        println!("{}", editor.try_borrow_mut().is_err()); // => true
    }
    editor.borrow_mut().push("mint");
    println!("{:?}", list.borrow()); // => ["tea", "mint"]
}
```

`Rc` solves shared ownership. `RefCell` enforces [borrowing](./10-references-and-borrowing.md)
at runtime. Multiple `Ref` guards can read together. A `RefMut`
guard needs exclusive access. Calling `borrow_mut` during the
first block would panic. `try_borrow_mut` reports the conflict.

<details>
<summary><strong>Under the hood</strong> · What does the borrow check cost?</summary>

`RefCell` keeps state in the cell and updates it when guards
are created and dropped. It doesn't need a separate allocation.
The `Rc` in this example supplies that allocation. Underneath,
`UnsafeCell` permits interior mutation. It gives no permission
to create overlapping exclusive references or cause data races.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Initializing on demand

`catalog_names.rs`

```rust
use std::sync::{LazyLock, OnceLock};

static NAMES: LazyLock<Vec<&str>> = LazyLock::new(|| vec!["tea", "mint"]);

fn main() {
    let first = OnceLock::new();
    println!("{}", first.get_or_init(|| NAMES[0])); // => tea
    println!("{}", first.get_or_init(|| NAMES[1])); // => tea
}
```

`LazyLock` stores the recipe when we declare it. `OnceLock` lets
the first caller supply the value. After a panic during initialization
`OnceLock` remains empty and can be tried again. `LazyLock` is
poisoned and future access panics. Use a simple constant for a
fixed list when no runtime setup is needed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [27. Smart pointers](./27-smart-pointers.md) · [Contents](./README.md#contents) · [29. Modules and crates](./29-modules-and-crates.md) →
