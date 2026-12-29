<a id="readme-top"></a>

## Enums and pattern matching

An order can be waiting, ready at a particular desk or canceled
for a reason. An **enum** lets each case carry exactly the data
that makes sense for it.

### Giving each case its data

`orders.rs`

```rust
enum Order {
    Waiting,
    Ready { desk: u8 },
    Canceled(String),
}

fn show(order: &Order) {
    match order {
        Order::Waiting => println!("Please wait"),
        Order::Ready { desk } => println!("Desk {desk}"),
        Order::Canceled(reason) => println!("Canceled: {reason}"),
    }
}

fn main() {
    let orders = [
        Order::Waiting,
        Order::Ready { desk: 2 },
        Order::Canceled(String::from("sold out")),
    ];
    for order in &orders {
        show(order);
        // => Please wait
        // => Desk 2
        // => Canceled: sold out
    }
}
```

The three **variants** have unit, struct and tuple forms.
`match` must cover every possibility. Naming all three lets the
compiler point out the places we need to update when we add
another variant.

**Who owns `reason`?** We match a shared reference, so `reason`
borrows the string. Matching an owned `Order` by value could
move the string out. Match `&mut order` to edit a payload in place.

<details>
<summary><strong>Under the hood</strong> · Do we pay for every variant?</summary>

A value needs space for any one of its variants, including
alignment and a way to identify the active case. The compiler
can sometimes encode the case in a spare representation of a
field. See [`Option`](./17-option.md) for a documented guarantee.

A rare, large inline field can make every element of a
`Vec<Order>` larger. Boxing that field adds an allocation and
indirection only when we construct that case. Measure the
actual types before choosing.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a pattern

`rates.rs`

```rust
fn rate(age: u8, member: bool) -> &'static str {
    match age {
        0..=5 => "free",
        6 | 7 => "junior",
        years @ 8..=17 if member && years >= 12 => "club",
        8..=17 => "student",
        _ => "regular",
    }
}

fn main() {
    println!("{}", rate(12, true)); // => club
    println!("{}", rate(12, false)); // => student
}
```

| Pattern | What does it do? |
|---|---|
| `6 \| 7` | Accept either value. Both sides must bind the same names with compatible types and modes. |
| `years @ 8..=17` | Check the range and keep the matched value as `years`. |
| `if member` after a pattern | Add a guard. If it fails, try the next arm. |
| `Order::Ready { desk, .. }` | Bind `desk` and ignore any other fields. |
| `[first, rest @ ..]` | Match a nonempty slice, keeping its head and tail. |
| `_` | Match anything without binding it. `_name` still binds and can move a value. |

Guarded arms alone can't prove exhaustiveness. Keep an unguarded
case for the remaining values. A bare name in a pattern usually
introduces a new binding. Compare with an existing local in a guard.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Handling one case

`route.rs`

```rust
fn destination(line: &str) -> &str {
    let Some((kind, rest)) = line.split_once(' ') else {
        return "missing address";
    };
    if kind == "send"
        && let Some(city) = rest.strip_prefix("to ")
        && !city.is_empty()
    {
        return city;
    }
    "unknown route"
}

fn main() {
    println!("{}", destination("send to York")); // => York
    println!("{}", destination("send")); // => missing address
}
```

Use `if let` or a chain of conditions when one successful path
needs work. Use `let ... else` to put the successful bindings in
the surrounding scope. Its `else` must leave that path with
`return`, `break`, `continue` or another diverging expression.

An ordinary `let (row, column) = pair;` always matches a pair.
`let Some(x) = value;` could fail, so it needs a plan for `None`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [15. Structs and methods](./15-structs-and-methods.md) · [Contents](./README.md#contents) · [17. Option](./17-option.md) →
