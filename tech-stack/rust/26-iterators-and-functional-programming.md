<a id="readme-top"></a>

## Iterators and functional programming

We want the total price of the first two drinks within a budget.
An **iterator** produces one item at a time. We can describe
which items we want before deciding how to use them.

### Choosing what to yield

| Starting with `v: Vec<T>` | Item type | What happens to `v`? |
|---|---|---|
| `v.iter()` or `for x in &v` | `&T` | We can read the elements. |
| `v.iter_mut()` or `for x in &mut v` | `&mut T` | We can update elements in place. |
| `v.into_iter()` or `for x in v` | `T` | The iterator takes ownership of the vector. |
| `v.iter().copied()` | `T` where `T: Copy` | Copy each element we use. |
| `v.iter().cloned()` | `T` where `T: Clone` | Clone each element we use. |

`IntoIterator` converts a value into an iterator. The `for` loop
uses that conversion, then asks for `next()` until it gets `None`.

`mark_down.rs`

```rust
fn main() {
    let mut prices = vec![100_u32, 150, 200];
    for price in &mut prices {
        *price -= 25;
    }
    let mut sale = prices.into_iter();
    println!("{:?}", sale.next()); // => Some(75)
    println!("{}", sale.sum::<u32>()); // => 300
}
```

`sum` consumes the remaining iterator. To keep part for later,
use `iter.by_ref().take(2)` and then continue with `iter`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building a lazy pipeline

`specials.rs`

```rust
fn main() {
    let prices = [200_u32, 100, 125, 50];
    let mut seen = 0;
    let offers = prices
        .into_iter()
        .inspect(|_| seen += 1)
        .filter(|&price| price <= 150)
        .take(2)
        .map(u64::from);

    let total: u64 = offers.sum();
    println!("{total} cents from {seen} checks"); // => 225 cents from 3 checks
}
```

Building the chain doesn't examine a price. `sum` asks for
items, `filter` skips 200 and `take` stops after two matches.
Moving `take(2)` before `filter` would examine only 200 and 100.
The last price never reaches `inspect`.

| Adapter or consumer | When to use it |
|---|---|
| `map(f)` | Transform each item. |
| `filter(test)` | Keep items for which the predicate on a reference succeeds. |
| `filter_map(f)` | Transform and keep just the `Some` results. |
| `flat_map(f)` | Produce zero or more items per input and visit them in sequence. |
| `zip(other)` | Pair corresponding items, stopping at the shorter input. |
| `find(test)`, `any(test)`, `all(test)` | Stop as soon as the answer is known. |
| `fold(initial, f)` | Combine items into an accumulator, including the empty case. |
| `reduce(f)` | Start with the first item and return `None` for empty input. |
| `collect::<Vec<_>>()` | Keep the results for later indexing or repeated passes. |

<details>
<summary><strong>Under the hood</strong> · Where are the intermediate collections?</summary>

The adapters here hold an iterator and a little state, including
the [closures](./25-closures-and-function-pointers.md). Each request pulls the next useful item
through the chain. The calculation uses constant extra space.
An adapter can still do expensive work, for example cloning
strings. Filter before cloning if only the matches need copies.
See [zero-cost abstractions](./40-zero-cost-abstractions-and-performance.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Returning an iterator

The cashier wants the first affordable price. The manager wants
to know how many prices qualify. Both can start with the same
selection rule and choose their own stopping point.

`offers.rs`

```rust
fn offers(prices: &[u32], limit: u32) -> impl Iterator<Item = u32> {
    prices.iter().copied().filter(move |&price| price <= limit)
}

fn main() {
    let prices = [200, 100, 125, 50];
    println!("{:?}", offers(&prices, 125).next()); // => Some(100)
    println!("{}", offers(&prices, 125).count()); // => 3
}
```

`impl Iterator` hides the adapter types. The `move` closure
keeps a copy of `limit` after the function returns. In the 2024
edition the hidden return type can capture the input lifetime
without a written lifetime bound. Although each **item** is an
owned integer, the **iterator** still borrows the slice.

Each call starts a new pass. To keep the matches independently
of `prices`, collect them while the input is still available.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stopping on failure

`parse_list.rs`

```rust
use std::num::ParseIntError;

fn quantities(text: &str) -> Result<Vec<u32>, ParseIntError> {
    text.split_whitespace().map(str::parse).collect()
}

fn main() -> Result<(), ParseIntError> {
    println!("{:?}", quantities("2 3 5")?); // => [2, 3, 5]
    println!("{}", quantities("2 x 5").is_err()); // => true
    let total = [200_u8, 100].into_iter().try_fold(0_u8, u8::checked_add);
    println!("{total:?}"); // => None
    Ok(())
}
```

The target type tells `collect` to stop on the first `Err`.
`Vec<Result<_, _>>` would keep each outcome. Using `filter_map`
with `parse().ok()` would silently discard invalid input.
`try_fold` short-circuits too and needs no vector for a running sum.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing an iterator

`countdown.rs`

```rust
struct Countdown(u8);

impl Iterator for Countdown {
    type Item = u8;

    fn next(&mut self) -> Option<Self::Item> {
        let current = self.0;
        self.0 = current.checked_sub(1)?;
        Some(current)
    }
}

fn main() {
    let last = Countdown(3).collect::<Vec<_>>();
    println!("{last:?}"); // => [3, 2, 1]
}
```

The [associated type](./22-traits-and-bounds.md) and `next` give us the other iterator
methods through their default implementations. This countdown
stays exhausted at zero. An arbitrary iterator can yield another
item after `None`. Use `fuse()` if we need permanent exhaustion.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [25. Closures and function pointers](./25-closures-and-function-pointers.md) · [Contents](./README.md#contents) · [27. Smart pointers](./27-smart-pointers.md) →
