<a id="readme-top"></a>

## Closures and function pointers

We can pass a pricing rule to a function just as we pass a number.
A **closure** can also remember a value from the scope where we
created it, such as today's discount.

### Passing a function

`adjust.rs`

```rust
fn half(price: u32) -> u32 {
    price / 2
}

fn adjusted(price: u32, rule: fn(u32) -> u32) -> u32 {
    rule(price)
}

fn main() {
    println!("{}", adjusted(100, half)); // => 50
    println!("{}", adjusted(100, |n| n.saturating_sub(10))); // => 90
}
```

`half` supplies the function. `half(100)` calls it. A function
item and a closure with no captures can coerce to a function
pointer with the matching signature. A closure that borrows
today's discount needs somewhere to keep that reference.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Capturing a value

`budget.rs`

```rust
fn within(limit: u32) -> impl Fn(u32) -> bool {
    move |price| price <= limit
}

fn main() {
    let affordable = within(150);
    println!("{}", affordable(125)); // => true
    println!("{}", affordable(200)); // => false
}
```

The names between the bars are parameters. `limit` comes from
the surrounding function. `move` captures it by value, copying
this `u32` into the closure so we can call it after `within`
returns. A captured `String` would move. Capturing a reference
by value still leaves its [lifetime](./11-lifetimes.md) to satisfy.

<details>
<summary><strong>Under the hood</strong> · Does a closure allocate?</summary>

Each closure expression has its own anonymous type. Think of an
instance as a record of the captured data. A borrowed capture can
be just a reference. A by-value capture can be a large array.
Returning `impl Fn` here needs no box. A `Box<dyn Fn(u32) -> bool>`
can hold several different closure types behind one interface.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a call trait

| Bound | What can the caller do? | Example |
|---|---|---|
| `FnOnce() -> T` | Consume the callable for one call. | Move a saved message out. |
| `FnMut() -> T` | Call repeatedly with exclusive access. | Increment a private counter. |
| `Fn() -> T` | Call repeatedly through shared access. | Read a captured limit. |

Every closure implements `FnOnce`. A closure that doesn't move
out of its captures can also implement `FnMut`. If it only
requires shared access to them, it can implement `Fn` as well.
`Fn` alone doesn't promise purity. A call can still print.

`numbering.rs`

```rust
fn twice(mut next: impl FnMut() -> u32) -> (u32, u32) {
    (next(), next())
}

fn main() {
    let mut ticket = 0;
    let issue = || {
        ticket += 1;
        ticket
    };
    println!("{:?}", twice(issue)); // => (1, 2)
    println!("{ticket}"); // => 2

    let message = String::from("sold");
    let finish = move || message;
    println!("{}", finish()); // => sold
}
```

The first closure borrows `ticket` mutably. `twice` takes it by
value and calls it twice. The last closure gives away its
`String` and can't be called again.

**Does `move` mean a single call?** The `affordable` example
uses `move` and works twice. Capture describes how the data
gets in. The body determines which call traits are available.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [24. Trait objects and dispatch](./24-trait-objects-and-dispatch.md) · [Contents](./README.md#contents) · [26. Iterators and functional programming](./26-iterators-and-functional-programming.md) →
