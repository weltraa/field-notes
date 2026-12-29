<a id="readme-top"></a>

## Functions and tuples

A function gives a calculation a name. At the call site the
argument labels tell us what the inputs mean. Inside the body
the parameters give us shorter names to work with.

### Declaring and calling a function

`Tickets.swift`

```swift
func cost(of tickets: Int, at price: Int = 4) -> Int {
    tickets * price
}

func total(_ amounts: Int...) -> Int {
    var sum = 0
    for amount in amounts {
        sum += amount
    }
    return sum
}

print(cost(of: 3)) // => 12
print(cost(of: 3, at: 5)) // => 15
print(total(12, 15, 2), total()) // => 29 0
```

| Spelling | What the caller writes |
|---|---|
| `func greet(name: String)` | `greet(name: "Ada")`. One name serves both roles. |
| `of tickets: Int` | `of: 3`. The body uses `tickets`. |
| `_ amounts: Int...` | Zero or more unlabeled integers. The body receives an array. |
| `at price: Int = 4` | Omit `at:` to use the default. |

Supply arguments in declaration order. A single expression can
supply the return value implicitly. A function without a result
annotation returns `Void`, the empty tuple `()`. A function whose
return type is `Never` can't return normally.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Returning several values

`Clock.swift`

```swift
func parts(of seconds: Int) -> (minutes: Int, seconds: Int) {
    (seconds / 60, seconds % 60)
}

let duration = parts(of: 125)
print(duration.minutes, duration.seconds) // => 2 5
let (_, leftover) = parts(of: 90)
print(leftover) // => 30
```

A **tuple** groups a fixed number of values that can have different
types. Access by name, by position (`duration.0`) or by destructuring.
Use a [structure](./15-structures-and-classes.md) when the result has rules, methods or a name
we'll reuse across several APIs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing a function

`Apply.swift`

```swift
func doubled(_ number: Int) -> Int { number * 2 }

func twice(_ operation: (Int) -> Int, on input: Int) -> Int {
    operation(operation(input))
}

let change: (Int) -> Int = doubled
print(twice(change, on: 3)) // => 12
```

`doubled` is a value. `doubled(3)` is a call. The function type
records the input and result types. Argument labels and default
values belong to the declaration, so call `change(3)` directly.

**Overloads** share a base name. Different argument labels, types
or an expected result type can distinguish them. If a reference
like `let change = doubled` becomes ambiguous, supply its type or
choose a more descriptive [name](./39-api-design.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Updating an argument

`Restock.swift`

```swift
func restock(_ count: inout Int, by delivery: Int) {
    count += delivery
}

var stock = 3
restock(&stock, by: 4)
print(stock) // => 7
```

Parameters are constants by default. `inout` gives the function
temporary [exclusive access](./29-memory-safety-and-exclusive-access.md) to a writable argument. The
ampersand makes that effect visible at the call. Return a value
when the caller should be free to keep the original.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Sets and dictionaries](./9-sets-and-dictionaries.md) · [Contents](./README.md#contents) · [11. Closures](./11-closures.md) →
