<a id="readme-top"></a>

## Control flow

Use a branch to choose a value and a loop to repeat a step.
In Rust both `if` and `loop` can give us an answer directly.

### Choosing a branch

`pickup.rs`

```rust
fn main() {
    let waiting = 4;
    let desks = if waiting > 3 { 2 } else { 1 };
    let message = match waiting {
        0 => "closed",
        1..=3 => "one desk",
        _ => "both desks",
    };
    println!("{desks} open, use {message}"); // => 2 open, use both desks
}
```

The condition of `if` must have type `bool`. When we use the
result, both paths need compatible types. Without `else` the
missing branch gives `()`.

`match` tries the patterns in order and runs the first arm that
fits. `_` covers everything left. There's no fallthrough. See
[pattern matching](./16-enums-and-pattern-matching.md) for pulling values out of a case.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a loop

| Form | When does it stop? |
|---|---|
| `for item in items` | When the iterator runs out. |
| `for i in 0..n` | Before `n`. For `n == 0` the body never runs. |
| `for i in 1..=n` | After including `n` if the range reaches it. |
| `while condition` | When the test at the top becomes false. |
| `while let Some(x) = items.pop()` | When the pattern stops matching. |
| `loop` | On an explicit exit, such as `break` or `return`. |

`tickets.rs`

```rust
fn main() {
    let mut total = 0;
    for (index, count) in [2, 0, 3].into_iter().enumerate() {
        if count == 0 {
            continue;
        }
        total += count;
        println!("Desk {} sold {count}", index + 1);
        // => Desk 1 sold 2
        // => Desk 3 sold 3
    }
    println!("Total {total}"); // => Total 5
}
```

`continue` skips the rest of this iteration. `enumerate` supplies
the original position. Filtering out zeros **before** numbering
would call the last desk 2. Use [iterators](./26-iterators-and-functional-programming.md) to express which
order we want.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Leaving a loop

An ordinary `break` exits the innermost loop. A label lets us
leave a particular loop or block with the result of a search.

`first_seat.rs`

```rust
fn main() {
    let rows = [[false, false], [false, true]];
    let seat = 'search: {
        for (row, seats) in rows.iter().enumerate() {
            for (column, &free) in seats.iter().enumerate() {
                if free {
                    break 'search Some((row, column));
                }
            }
        }
        None
    };
    println!("{seat:?}"); // => Some((1, 1))
}
```

`break 'search` leaves the labeled block around both loops.
`None` handles a full room. We can also `break value` from
`loop`. A `for` or `while` can finish on its own and doesn't
accept a value on a break targeting that loop.

**When should we use `return`?** If finding the seat ends the
entire function, `return Some((row, column));` saves the label.
Here we still want to print the result.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Operators and conversions](./5-operators-and-conversions.md) · [Contents](./README.md#contents) · [7. Functions](./7-functions.md) →
