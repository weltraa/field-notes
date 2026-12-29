<a id="readme-top"></a>

## Variables, constants and type inference

How does Swift know that `count` is a number if we never write
`Int`? **Type inference** lets the compiler work out a type from
the expression and the context where we use it. Swift is
**statically typed**. Even when we omit the annotation, the
compiler checks the operations we perform on that type.

### Constants and variables

`Counts.swift`

```swift
let capacity = 12
var count = 4
count += 3

let remaining: Int
if count < capacity {
    remaining = capacity - count
} else {
    remaining = 0
}

print(count, remaining) // => 7 5
// count = "seven"      // Error. count has type Int.
// capacity = 14        // Error. capacity is a constant.
```

Start with `let`. Use `var` when the binding needs to change. Both
keep their declared or inferred type. The compiler checks that we
initialize `remaining` on every path before reading it and that we
give it a value only once on each path.

A local name is visible in its enclosing scope after we declare it.
An inner block can reuse that name. This **shadowing** is useful
when [unwrapping a value](./6-optionals.md#optional-binding), but easy to
overlook when we meant to update the outer variable.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What the compiler infers

| Declaration | Type | Why? |
|---|---|---|
| `let limit = 8` | `Int` | Default for an integer literal |
| `let scale = 0.5` | `Double` | Default for a floating-point literal |
| `let scale: Float = 2` | `Float` | The annotation supplies a type for the literal. |
| `let letter = "K"` | `String` | Even one character defaults to a string. |
| `let letter: Character = "K"` | `Character` | The context asks for one character. |
| `let ready = true` | `Bool` | Boolean literal |
| `var names: [String] = []` | `Array<String>` | An empty array needs an element type. |
| `var note: String? = nil` | `Optional<String>` | `nil` needs context too. |

`Scale.swift`

```swift
let distance = 5
let half: Double = 5 / 2
let roundedDown = distance / 2

print(half) // => 2.5
print(Double(roundedDown)) // => 2.0
```

In the first division, the result type helps select `Double`
arithmetic for both literals. In the second, `distance` already
has type `Int`. To keep the fraction, write `Double(distance) / 2`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What type safety buys us

A `typealias` gives an existing type another name. For example,
`typealias Meters = Int` helps explain a declaration. A function
that takes `Meters` would still accept minutes stored in an `Int`.

`Distances.swift`

```swift
struct Meters {
    let value: Int
}

struct Minutes {
    let value: Int
}

func label(for distance: Meters) -> String {
    "\(distance.value) m"
}

print(label(for: Meters(value: 30))) // => 30 m
// print(label(for: Minutes(value: 30))) // Error. Wrong unit.
```

Swift distinguishes these [structures](./15-structures-and-classes.md) by their declarations
even though both have a single `Int` field. This is **nominal
typing**. Use distinct types when mixing up two inputs would be
an error.

<details>
<summary><strong>Under the hood</strong> · Does type inference run each time we assign a value?</summary>

The compiler resolves the types and selects compatible operations
before the program runs. Some checks still depend on runtime data.
For instance, it can check that an array index is an `Int` without
knowing whether a particular array contains that index.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Numbers and conversions](./3-numbers-and-conversions.md) →
