<a id="readme-top"></a>

## Closures

A **closure** groups code with the values it needs from the
surrounding scope. We can pass it to a function, return it from a
function or save it to run later.

### Reading a closure

`Sorted.swift`

```swift
let scores = [4, 8, 3]
let higher = { (left: Int, right: Int) -> Bool in
    left > right
}

print(scores.sorted(by: higher)) // => [8, 4, 3]
print(scores.sorted { $0 > $1 }) // => [8, 4, 3]
print(scores.sorted(by: >)) // => [8, 4, 3]
```

| Part | What does it do? |
|---|---|
| `{ ... }` | Delimits the closure expression. |
| `(left: Int, right: Int) -> Bool` | Names the parameters and specifies the result. |
| `in` | Separates the signature from the body. |
| `$0`, `$1` | Refer to the first two arguments when we omit the parameter list. |

A final closure argument can follow the parentheses. When it's the
only argument, we can omit the parentheses too. Use names when
several shorthand arguments would make the expression hard to read.

A sorting predicate must give a strict weak ordering. Use `>`
for descending integers. `>=` would place a value before itself.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Capturing a variable

`CounterFactory.swift`

```swift
func makeCounter(start: Int) -> () -> Int {
    var count = start
    return {
        count += 1
        return count
    }
}

let next = makeCounter(start: 10)
let alsoNext = next
let other = makeCounter(start: 10)
print(next()) // => 11
print(alsoNext()) // => 12
print(other()) // => 11
```

The first two names refer to the same closure. They share access
to one `count`. Calling the factory again creates another variable.

`Snapshot.swift`

```swift
func compare() {
    var limit = 3
    let current = { limit }
    let initial = { [limit] in limit }
    limit = 7
    print(current(), initial()) // => 7 3
}

compare()
```

The **capture list** evaluates its entries when we create the
closure. Capturing a class reference this way keeps a reference to
the same instance. For nonowning captures see [ARC](./27-automatic-reference-counting.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Saving a callback

`Notifier.swift`

```swift
struct Notifier {
    var onEvent: ((String) -> Void)?

    mutating func register(_ handler: @escaping (String) -> Void) {
        onEvent = handler
    }
}

var notifier = Notifier()
notifier.register { message in print(message) }
notifier.onEvent?("Ready") // => Ready
```

A direct function parameter is nonescaping by default. Add
`@escaping` when it may outlive the call. Document when a stored
callback runs and how the caller can remove it. Here we can clear
`onEvent` by assigning `nil`.

<details>
<summary><strong>Under the hood</strong> · Does each closure allocate memory?</summary>

The compiler can inline a nonescaping closure or keep its captures
in local storage. An escaping closure may need a heap context.
Closures that share a mutable local may also share a heap box for
that variable. The observable sharing is what the language
guarantees. An exact number of allocations depends on optimization.

</details>

`@autoclosure` wraps an argument expression in a parameterless
closure. It's what lets [`??`](./6-optionals.md#nil-coalescing) delay evaluation
of its fallback. Use an explicit closure when the caller needs to
see that work might be delayed or repeated.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. Functions and tuples](./10-functions-and-tuples.md) · [Contents](./README.md#contents) · [12. Functional programming](./12-functional-programming.md) →
