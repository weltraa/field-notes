<a id="readme-top"></a>

## Generics and constraints

We want one stack for strings and another for integers. We should
be able to push a string onto the first one and get a string back
without a cast. **Generics** let us express that relationship once.

### A generic type

`Stack.swift`

```swift
struct Stack<Element> {
    private var storage: [Element] = []

    mutating func push(_ item: Element) {
        storage.append(item)
    }

    mutating func pop() -> Element? {
        storage.popLast()
    }
}

var names = Stack<String>()
names.push("Ada")
names.push("Eve")
print(names.pop() ?? "empty") // => Eve

var scores = Stack<Int>()
scores.push(7)
print(scores.pop() ?? 0) // => 7
// scores.push("7")      // Error. This stack requires Int.
```

`Element` is a **type parameter**. `Int` is the **type argument**
in `Stack<Int>`. Each use of `Element` in that specialization
stands for the same type. A stack with no elements can still tell
us the type that `pop()` might return.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Constraining a function

`Find.swift`

```swift
func matches<T: Equatable>(_ value: T, either a: T, or b: T) -> Bool {
    value == a || value == b
}

func begins<C: Collection>(with item: C.Element, in values: C) -> Bool
where C.Element: Equatable {
    values.first == item
}

print(matches("M", either: "S", or: "M")) // => true
print(begins(with: 4, in: [4, 7])) // => true
print(begins(with: 4, in: [Int]())) // => false
```

`T: Equatable` gives the body permission to use `==`. A generic
function must type-check for every type allowed by its signature.
The caller supplies values and the compiler infers the type
arguments.

| Constraint | Meaning |
|---|---|
| `T: Comparable` | `T` supports ordering. |
| `T: Hashable & Sendable` | `T` meets both requirements. |
| `C.Element: Equatable` | The [associated type](./23-associated-types.md) supports equality. |
| `A.Element == B.Element` | The two element types must be the same. The containers can differ. |
| `T: ~Copyable` | The argument can also be [noncopyable](./30-ownership-and-noncopyable-types.md). |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Conditional extensions

`Pair.swift`

```swift
struct Pair<Value> {
    let left: Value
    let right: Value
}

extension Pair: Equatable where Value: Equatable {}

extension Pair where Value: Comparable {
    var smaller: Value { min(left, right) }
}

let pair = Pair(left: 8, right: 3)
print(pair.smaller) // => 3
print(pair == Pair(left: 8, right: 3)) // => true
```

Only pairs whose values support equality gain `Equatable`.
The second extension adds a member under a stronger condition.
Keep requirements on the operation that needs them so a pair
of unordered values can still use the rest of the type.

<details>
<summary><strong>Under the hood</strong> · Does each type argument produce a copy of the machine code?</summary>

Swift can share generic code using type metadata and protocol
witnesses. When concrete types and the body are visible, the
optimizer may specialize the code, inline operations and eliminate
indirect calls. Specializations can cost build time and binary
space. A generic declaration alone promises neither outcome.

See [opaque types and existentials](./24-opaque-types-and-existentials.md) for cases where only
the producer knows the concrete result type.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [21. Protocols and extensions](./21-protocols-and-extensions.md) · [Contents](./README.md#contents) · [23. Associated types](./23-associated-types.md) →
