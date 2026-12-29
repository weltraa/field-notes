<a id="readme-top"></a>

## Property wrappers

Several settings have to stay between zero and one hundred. We
can repeat a setter for each setting or put the rule in a
**property wrapper** and reuse it.

### Wrapping a property

`Mixer.swift`

```swift
@propertyWrapper
struct Percentage {
    private var value: Int

    init(wrappedValue: Int) {
        value = Self.limit(wrappedValue)
    }

    var wrappedValue: Int {
        get { value }
        set { value = Self.limit(newValue) }
    }

    private static func limit(_ input: Int) -> Int {
        min(100, max(0, input))
    }
}

struct Mixer {
    @Percentage var volume = 120
    @Percentage var balance = 50
}

var mixer = Mixer()
print(mixer.volume) // => 100
mixer.volume = -3
print(mixer.volume, mixer.balance) // => 0 50
```

The initializer handles the starting value. The setter handles
subsequent writes. If we only checked in the setter, the first
read could give us 120. Each property has its own wrapper.

<details>
<summary><strong>Under the hood</strong> · Where does Swift keep the wrapper?</summary>

For `volume` the compiler synthesizes private storage named
`_volume` of type `Percentage`. Inside `Mixer`, reading `volume`
uses `_volume.wrappedValue`. An explicit initializer could assign
`_volume = Percentage(wrappedValue: initial)`.

The wrapper is a structure with one stored integer. A wrapper
doesn't inherently need a heap allocation. Extra stored fields,
reference members and work in accessors still have costs.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Projecting another value

A settings editor might need to know whether the user changed a
field. We can expose that information separately from its value.

`Settings.swift`

```swift
@propertyWrapper
struct Tracked {
    private let original: String
    var wrappedValue: String

    init(wrappedValue: String) {
        original = wrappedValue
        self.wrappedValue = wrappedValue
    }

    var projectedValue: Bool { wrappedValue != original }
}

struct Settings {
    @Tracked var name = "North"
}

var settings = Settings()
print(settings.$name) // => false
settings.name = "West"
print(settings.name, settings.$name) // => West true
settings.name = "North"
print(settings.$name) // => false
```

| Expression | What we get |
|---|---|
| `settings.name` | The current string |
| `settings.$name` | The Boolean returned by `projectedValue` |
| `_name` inside `Settings` | The `Tracked` wrapper itself |

The projection tells us whether the value **differs now**. It
doesn't record a history of assignments. Keeping the original
can prolong the lifetime of a [string buffer](./28-copy-on-write.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing where the rule belongs

- For a property derived from other fields, use a
  [computed property](./16-properties-and-methods.md#stored-and-computed-properties).
- For a reaction specific to one field, use an observer. An
  observer can compare the old and new values after a write.
- For a storage or access policy shared across many properties,
  use a wrapper. Document what the projection means.
- If the unit must stay valid when passed to another function,
  give it its own type and [initializer](./17-initialization.md#rejecting-invalid-input).
  Reading `mixer.volume` gives an ordinary `Int`. The wrapper's
  restriction ends at the property.

Clamping suits a volume control. Silently changing an invalid
payment amount would hide an error. Reject that input instead.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [18. Subscripts and key paths](./18-subscripts-and-key-paths.md) · [Contents](./README.md#contents) · [20. Inheritance and type casting](./20-inheritance-and-type-casting.md) →
