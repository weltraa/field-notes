<a id="readme-top"></a>

## Variables and constants

A **binding** gives a value a name. Start with `let`. Add `mut`
when we mean to change the value through that binding.

### Binding a value

`stock.rs`

```rust
fn main() {
    let delivered: u32 = 12;
    let mut left = delivered;
    left -= 5;
    println!("{delivered} arrived, {left} left"); // => 12 arrived, 7 left
}
```

`left` starts with a [copy](./9-ownership-and-move-semantics.md) of the count. Updating it leaves
`delivered` alone. The annotation after `delivered` supplies a type
for both bindings.

| Form | What can we do next? |
|---|---|
| `let n = 3;` | Read `n` or pass it on. |
| `let mut n = 3;` | Also assign another value of the same type. |
| `let n: u32;` | Assign once on each path that reaches a read. |
| `let (row, col) = (2, 5);` | Use a pattern to introduce two names. |

The compiler checks that a local has a value before we read it.
There's no implicit zero for an uninitialized count.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reusing a name

**Shadowing** introduces a new binding with the same name.
We might start with a line of text and keep only its length.

`spaces.rs`

```rust
fn main() {
    let spaces = "   ";
    let spaces = spaces.len();
    {
        let spaces = spaces * 2;
        println!("{spaces}"); // => 6
    }
    println!("{spaces}"); // => 3
}
```

The right side can still see the previous binding. The second
`spaces` has type `usize`. A plain assignment to a mutable
string binding couldn't change its type.

<details>
<summary><strong>Under the hood</strong> · When is the old value destroyed?</summary>

A new name can hide an old one while both values are still alive.
An old lock guard can keep the lock until the end of its block.
Use a smaller block or [drop the guard](./12-drop-and-resource-management.md) before taking the
lock again.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Naming a constant

`trays.rs`

```rust
const fn slots(rows: usize, columns: usize) -> usize {
    rows * columns
}

const CAPACITY: usize = slots(2, 3);
static EMPTY: [bool; CAPACITY] = [false; CAPACITY];

fn main() {
    let mut tray = EMPTY;
    tray[0] = true;
    println!("{} {} {}", tray.len(), tray[0], EMPTY[0]); // => 6 true false
}
```

| Declaration | Choose it when |
|---|---|
| `let` | A local value depends on this call. |
| `const` | We need a compile-time value, such as an array length. |
| `static` | We need one named location for the life of the program. |
| `const fn` | The same function should work in constant expressions and at runtime. |

Constants and statics require a type and a constant initializer.
Uses of a constant needn't share an address. Reading `EMPTY` by
value copies the array. `&EMPTY` borrows the original.

For shared state initialized on first use, see [`LazyLock`](./28-interior-mutability.md).
Prefer local state when each caller needs a separate counter.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Data types and limits](./3-data-types-and-limits.md) · [Contents](./README.md#contents) · [5. Operators and conversions](./5-operators-and-conversions.md) →
