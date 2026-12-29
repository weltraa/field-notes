<a id="readme-top"></a>

## Tuples, arrays and slices

A shelf has a row and a column. A tray has six identical slots.
A customer may want to see only the first two slots. Tuples,
arrays and slices let us express these three choices.

### Grouping values

`locations.rs`

```rust
fn main() {
    let shelf = ("West", 3_u8);
    let (aisle, row) = shelf;
    let mut slots = [0_u16; 6];
    slots[2] = 5;
    println!("{aisle} {row}"); // => West 3
    println!("{} in {} slots", slots[2], slots.len()); // => 5 in 6 slots
}
```

| Type | Meaning | Access |
|---|---|---|
| `(&str, u8)` | A pair. Each position has its own type. | `shelf.0`, `shelf.1` |
| `(u8,)` | A one-element tuple. `(3)` just groups an expression. | `item.0` for a binding named `item` |
| `[u16; 6]` | Six adjacent values. The length belongs to the type. | `slots[i]` |
| `&[u16]` | A shared view of a run of values. | `view[i]` or `view.get(i)` |
| `&mut [u16]` | An exclusive view of a run of values. | `view[i] = 2;` |

`[value; n]` usually copies one value into each slot. For separate
owned strings, use `std::array::from_fn(|i| i.to_string())` and
give the result a type such as `[String; 4]`. The function runs
once per index.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Borrowing a range

`sample.rs`

```rust
fn total(counts: &[u16]) -> u64 {
    counts.iter().map(|&n| u64::from(n)).sum()
}

fn main() {
    let tray = [2, 4, 1, 3];
    let middle = &tray[1..3];
    println!("{middle:?}"); // => [4, 1]
    println!("{}", total(middle)); // => 5
    println!("{:?}", tray.get(3..6)); // => None
}
```

`..3` stops before index 3. `..=3` includes it. `1..` runs to
the end and `..` takes the whole range. An empty slice at the end
is valid. Indexing past the end panics. `get` gives us an
[`Option`](./17-option.md) for an untrusted index or range.

`total(&tray)` also works, as does `total(&orders)` for a
`Vec<u16>` named `orders`. Taking a slice costs constant time.
`middle.to_vec()` instead creates an owned copy of its elements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Splitting a slice

`pairs.rs`

```rust
fn main() {
    let counts = [2, 4, 1, 3, 0, 5];
    let increases = counts.windows(2).filter(|w| w[0] < w[1]).count();
    println!("{increases} increases"); // => 3 increases

    if let Some((morning, afternoon)) = counts.split_once(|&n| n == 0) {
        println!("{morning:?} then {afternoon:?}"); // => [2, 4, 1, 3] then [5]
    }
}
```

| Method | On `[2, 4, 1]` |
|---|---|
| `windows(2)` | Overlapping pairs `[2, 4]`, `[4, 1]` |
| `chunks(2)` | Disjoint groups `[2, 4]`, `[1]` |
| `chunks_exact(2)` | One complete pair and a `remainder()` of `[1]` |
| `split_at(1)` | A prefix `[2]` and a suffix `[4, 1]` |
| `split_once(\|&n\| n == 4)` | `Some` containing `[2]` and `[1]` |

Use a positive size for windows and chunks. `split_once` stops
at the first match and leaves out the separator. Use
[`split_at_mut`](./10-references-and-borrowing.md#borrowing-separate-parts) or `chunks_mut`
to edit disjoint groups.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Drop and resource management](./12-drop-and-resource-management.md) · [Contents](./README.md#contents) · [14. Strings and UTF-8](./14-strings-and-utf-8.md) →
