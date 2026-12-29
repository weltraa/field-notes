<a id="readme-top"></a>

## Generics

We need the first ticket in a line. Tomorrow we may need the
first name or the first price. A **generic** function can express
the relationship between the input and the answer once.

### Inferring a type

`front.rs`

```rust
fn front<T>(line: &[T]) -> Option<&T> {
    line.first()
}

fn main() {
    let names = [String::from("Ada"), String::from("Rae")];
    println!("{:?}", front(&names)); // => Some("Ada")
    println!("{:?}", front(&[10, 20])); // => Some(10)
    println!("{:?}", front::<u32>(&[])); // => None
}
```

The caller supplies a concrete type for `T`. Rust infers `String`
from `names`. The last call spells out `u32` because an empty
array gives no clues. The `::<...>` notation in an expression is
often called the *turbofish*.

We don't require `Copy`, `Clone` or an ordering. The result is
a reference to an existing element. The ordinary
[elision rules](./11-lifetimes.md) tie its lifetime to the slice.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Implementing a generic type

`pair.rs`

```rust
struct Pair<T> {
    left: T,
    right: T,
}

impl<T> Pair<T> {
    fn swap(&mut self) {
        std::mem::swap(&mut self.left, &mut self.right);
    }
}

impl<T: Ord> Pair<T> {
    fn smaller(&self) -> &T {
        std::cmp::min(&self.left, &self.right)
    }
}

fn main() {
    let mut sizes = Pair { left: 4, right: 2 };
    sizes.swap();
    println!("{} {}", sizes.left, sizes.right); // => 2 4
    println!("{}", sizes.smaller()); // => 2
}
```

`impl<T>` introduces a parameter. `Pair<T>` uses it. Both fields
must have the same type. Use two parameters as in `Pair<L, R>`
if that restriction doesn't make sense.

We put the [`Ord` bound](./22-traits-and-bounds.md) only on the implementation that
needs comparisons. We can still swap two unordered values.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Making the length a parameter

Two clerks counted the same row of bins. We want to know how
many positions changed. If their rows have different lengths,
we'd like the compiler to reject the comparison.

`changed_bins.rs`

```rust
fn changed<const N: usize>(before: &[u32; N], after: &[u32; N]) -> usize {
    before.iter().zip(after).filter(|(a, b)| a != b).count()
}

fn main() {
    println!("{}", changed(&[2, 5, 9], &[3, 5, 8])); // => 2
    println!("{}", changed(&[], &[])); // => 0
}
```

`N` is a constant parameter. `[u8; 3]` and `[u8; 4]` are
different types. Both inputs use the same `N`. This matters
because [`zip`](./26-iterators-and-functional-programming.md#building-a-lazy-pipeline)
stops when either input runs out. With slices we'd have to
compare lengths at runtime to catch a missing bin.

<details>
<summary><strong>Under the hood</strong> · Does one definition mean one copy of the code?</summary>

Rust typically generates specialized code for concrete uses of
a generic item. This is **monomorphization**. Knowing the types
can enable inlining and remove indirect calls. Many combinations
of types and lengths can increase compilation time and binary
size. The compiler can merge identical code. For runtime choice
see [trait objects](./24-trait-objects-and-dispatch.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [20. Maps, sets and heaps](./20-maps-sets-and-heaps.md) · [Contents](./README.md#contents) · [22. Traits and bounds](./22-traits-and-bounds.md) →
