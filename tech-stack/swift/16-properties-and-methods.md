<a id="readme-top"></a>

## Properties and methods

A **property** is a value we access through a type or an instance.
A **method** is a function we call on one. We'll give a shelf a
fixed capacity and let callers place books on it.

### Stored and computed properties

`Shelf.swift`

```swift
struct Shelf {
    let capacity: Int
    private(set) var count = 0
    var remaining: Int { capacity - count }
    var isFull: Bool { remaining == 0 }

    init(capacity: Int) {
        precondition(capacity >= 0)
        self.capacity = capacity
    }

    mutating func addBook() -> Bool {
        guard !isFull else { return false }
        count += 1
        return true
    }
}

var shelf = Shelf(capacity: 1)
print(shelf.remaining) // => 1
print(shelf.addBook()) // => true
print(shelf.addBook()) // => false
print(shelf.count) // => 1
```

- `capacity` and `count` are **stored**. `private(set)` lets the
  caller read the count while the shelf controls writes.
- `remaining` and `isFull` are **computed**. Each getter derives
  a result from current data. A getter alone makes a property
  read-only. Declare computed properties with `var`.
- A `mutating` method can change a structure or enum, even replace
  `self`. It requires a writable instance. `self.capacity` names
  the property when a parameter has the same name.

A precondition here states a programming requirement. For a
capacity supplied by a user, consider [`init?`](./17-initialization.md#rejecting-invalid-input).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Setters and observers

`Temperature.swift`

```swift
struct Temperature {
    var celsius: Double {
        didSet {
            if oldValue != celsius {
                print("Now \(celsius)")
            }
        }
    }

    var fahrenheit: Double {
        get { celsius * 1.8 + 32 }
        set { celsius = (newValue - 32) / 1.8 }
    }
}

var water = Temperature(celsius: 0)
print(water.fahrenheit) // => 32.0
water.fahrenheit = 212 // => Now 100.0
print(water.celsius) // => 100.0
```

We store a temperature only once. Assigning to `fahrenheit` runs
the setter and updates `celsius`. `willSet` can see `newValue`
before a write and `didSet` can see `oldValue` after it. Observers
can run even on equal assignments. The initial store while
initializing this structure doesn't trigger them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Lazy and type properties

`Index.swift`

```swift
struct Index {
    static let separator: Character = ","
    let line: String
    lazy var fields = line.split(separator: Self.separator)

    static func accepts(_ line: String) -> Bool {
        line.contains(separator)
    }
}

var index = Index(line: "red,blue")
print(Index.accepts(index.line)) // => true
print(index.fields.count) // => 2
```

`static` members belong to the type. `Self` refers to the type
here and `self` to the instance. A stored `lazy var` computes its
initial value on first access. Even that read can mutate the
structure. Make sure the instance is a `var`.

<details>
<summary><strong>Under the hood</strong> · When does the cached value become stale?</summary>

After the first read, `fields` has its own stored value. Changing
the input wouldn't recompute it, so we made `line` constant.
Use a computed property for a result that must always follow its
inputs. Lazy instance initialization alone doesn't synchronize
simultaneous first reads. Isolate shared state explicitly.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [15. Structures and classes](./15-structures-and-classes.md) · [Contents](./README.md#contents) · [17. Initialization](./17-initialization.md) →
