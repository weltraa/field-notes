<a id="readme-top"></a>

## Operators and expressions

An **operator** combines or changes values. The types on either
side help determine what it does. `+` adds two numbers, joins two
strings or concatenates two arrays.

### Common operators

| Expression | Meaning |
|---|---|
| `a + b`, `a - b`, `a * b`, `a / b`, `a % b` | Arithmetic and integer remainder |
| `a = b`, `a += b` | Assign or update a variable |
| `a == b`, `a != b` | Compare values for equality or inequality |
| `a === b`, `a !== b` | Compare [object identities](./15-structures-and-classes.md#sharing-an-instance) |
| `<`, `<=`, `>`, `>=` | Compare ordered values |
| `!a`, `a && b`, `a \|\| b` | Logical negation, AND and OR on `Bool` values |
| `a ?? b` | Use `b` when [`a` is absent](./6-optionals.md#nil-coalescing). |
| `a & b`, `a \| b`, `a ^ b`, `~a` | Bitwise AND, OR, exclusive OR and complement |
| `a << n`, `a >> n` | Shift bits left or right. |

Use `==` for a comparison. Assignment doesn't produce a Boolean
we can use as the condition in an `if`. Write `count += 1` to
increment a counter.

`Flags.swift`

```swift
let read: UInt8 = 1 << 0
let write: UInt8 = 1 << 1
var permissions = read | write
print(permissions) // => 3
permissions &= ~write
print((permissions & write) != 0) // => false
```

For an API with several independent flags, consider `OptionSet`.
It lets us name the flags and ask `permissions.contains(.write)`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Making a choice

`Share.swift`

```swift
func share(_ items: Int, among people: Int) -> String {
    let equal = people > 0 && items % people == 0
    return equal ? "\(items / people) each" : "No equal share"
}

print(share(12, among: 3)) // => 4 each
print(share(12, among: 0)) // => No equal share
```

The **ternary operator** `condition ? a : b` evaluates only the
chosen branch. For longer choices use [`if` or `switch`](./5-control-flow.md).

<details>
<summary><strong>Under the hood</strong> · Why doesn't the second call divide by zero?</summary>

`&&` stops when its left operand is false. `||` stops when its
left operand is true. This is **short-circuit evaluation**. Here
we skip both the remainder and the division. Putting the remainder
first would make the guard useless.

Keep effects such as writing a record in their own statements if
they must happen every time.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Ranges and precedence

| Range | Values covered |
|---|---|
| `2...5` | 2 through 5, including both ends |
| `2..<5` | 2, 3 and 4 |
| `2...` | From 2 onward |
| `...5`, `..<5` | Up to 5, including or excluding it |

`Window.swift`

```swift
let start = 2
let width = 3
let slots = start..<start + width
print(Array(slots)) // => [2, 3, 4]
print(slots.contains(5)) // => false
print((start..<start).isEmpty) // => true
```

Addition binds more tightly than a range operator. Use parentheses
when mixing less familiar operators, as in the bit test above.
A range requires ordered bounds. For a countdown, use
[`stride`](./5-control-flow.md#loops-and-early-exits).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Numbers and conversions](./3-numbers-and-conversions.md) · [Contents](./README.md#contents) · [5. Control flow](./5-control-flow.md) →
