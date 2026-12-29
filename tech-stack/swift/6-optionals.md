<a id="readme-top"></a>

## Optionals

A rain gauge can report zero millimeters or send no reading at
all. We want to keep those two answers distinct. An **optional**
`Int?` can hold an `Int` or be `nil`.

### Optional binding

`Rain.swift`

```swift
func report(_ text: String?) -> String {
    guard let text else { return "No reading" }
    if let amount = Int(text), amount >= 0 {
        return "\(amount) mm"
    }
    return "Invalid reading"
}

print(report("0")) // => 0 mm
print(report(nil)) // => No reading
print(report("dry")) // => Invalid reading
```

`guard let text` introduces a new, nonoptional `String` with the
same name for the rest of the function. `Int(text)` can fail too.
`if let` makes `amount` available in the remaining conditions and
in the success branch. Use `if var` for a writable local copy.

Checking `text != nil` alone leaves the type optional. A forced
unwrap, `text!`, traps if the value is absent. Bind once when the
next step needs the value.

A declaration like `var name: String!` is an **implicitly unwrapped
optional**. It can still be `nil`. A use that needs a `String`
can force an unwrap automatically and trap. Prefer `String?`
until a [valid initializer](./17-initialization.md) can guarantee a `String`.

<details>
<summary><strong>Under the hood</strong> · What does an optional contain?</summary>

`Int?` is shorthand for `Optional<Int>`, an [enum](./13-enumerations.md) with two
cases. `.some` holds a value, as in `.some(0)`, and `.none`
represents absence.
`nil` expresses absence in context. It isn't a special integer.

The representation depends on the wrapped type. A spare bit pattern
can encode absence in some types. For a byte every bit pattern
already represents a number, so an optional byte needs extra space.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Optional chaining

`Station.swift`

```swift
struct Station {
    var readings: [Int]
}

var station: Station? = Station(readings: [0, 3])
let first: Int? = station?.readings.first
print(first ?? -1) // => 0
station?.readings.append(5)
print(station?.readings.count ?? 0) // => 3

station = nil
station?.readings.append(8)
print(station?.readings.count == nil) // => true
```

`?.` continues only when there's a value. A missing station skips
the append. Since `first` already returns `Int?`, chaining leaves
us with `Int?`. We can't tell an empty station from a missing one
by looking at `first` alone.

Use `values?[i]` for an optional array and `callback?()` for an
optional function. An existing array still needs a valid index.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Nil coalescing

`Headings.swift`

```swift
func heading(_ title: String?, author: String?) -> String {
    title ?? author ?? "Untitled"
}

print(heading(nil, author: "Ada")) // => Ada
print(heading(nil, author: nil)) // => Untitled
print(heading("", author: nil).isEmpty) // => true
```

`a ?? b` evaluates `b` only if `a` is `nil`. Empty text and
`false` are present values. Pick a default only when it means the
same thing to the caller as missing data.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Transforming a value

`Minutes.swift`

```swift
let text: String? = "12"
let minutes = text.flatMap { Int($0) }
let label = minutes.map { "\($0) min" }
print(label ?? "Unknown") // => 12 min
```

Both operations skip the [closure](./11-closures.md) on `nil`. Use `map` for a
plain result and `flatMap` when the closure can return `nil` too.
Here `text.map { Int($0) }` would produce `Int??`. Keep both
layers only if their two kinds of absence matter. Use an
[error](./26-error-handling-and-result.md) when the caller needs to know why parsing failed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Control flow](./5-control-flow.md) · [Contents](./README.md#contents) · [7. Strings and Unicode](./7-strings-and-unicode.md) →
