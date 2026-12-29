<a id="readme-top"></a>

## Subscripts and key paths

A timetable maps each day to a departure. A **subscript** lets us
ask for `schedule[day]`. A **key path** lets us pass the choice
of a property to another piece of code.

### Designing a subscript

`Schedule.swift`

```swift
enum Day { case monday, tuesday }

struct Schedule {
    private var times: [Day: Int] = [:]

    subscript(day: Day) -> Int? {
        get { times[day] }
        set { times[day] = newValue }
    }
}

var schedule = Schedule()
schedule[.monday] = 9
print(schedule[.monday] ?? 0) // => 9
print(schedule[.tuesday] == nil) // => true
schedule[.monday] = nil
print(schedule[.monday] == nil) // => true
```

A subscript uses [property accessors](./16-properties-and-methods.md#setters-and-observers).
Omit the setter for a read-only view. Parameters have no argument
label by default. Write `subscript(day day: Day)` for the spelling
`schedule[day: .monday]`.

| Choice | Contract |
|---|---|
| `table[row, column]` | A caller that already knows valid coordinates can index directly. |
| `schedule[day]` returning `Int?` | A missing entry is ordinary. |
| `try schedule.departure(on: day)` | Use a method when the operation needs an explanation on failure. |

A bounds check on a dense grid and a missing entry in a sparse
schedule answer different questions. Document which inputs are
valid and what removal means.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Selecting a property

`Departures.swift`

```swift
struct Departure {
    let stop: String
    var hour: Int
}

let trips = [
    Departure(stop: "Mill", hour: 8),
    Departure(stop: "Lake", hour: 10),
]
let field: KeyPath<Departure, String> = \.stop
print(trips[0][keyPath: field]) // => Mill
print(trips.map(\.hour)) // => [8, 10]
```

`\Departure.stop` describes a path from a root type to a value.
The context lets us shorten it to `\.stop`. Following the path on
a particular departure reads its stop. We can chain components
as in `\Departure.stop.count`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing through a path

`Adjust.swift`

```swift
struct Order {
    var cups: Int
    var lids: Int
}

func addOne(to field: WritableKeyPath<Order, Int>, in order: inout Order) {
    order[keyPath: field] += 1
}

var order = Order(cups: 2, lids: 1)
addOne(to: \.lids, in: &order)
print(order.cups, order.lids) // => 2 2
```

| Type | Permission |
|---|---|
| `KeyPath<Root, Value>` | Read a value. |
| `WritableKeyPath<Root, Value>` | Write through a writable root. |
| `ReferenceWritableKeyPath<Root, Value>` | Write through a reference, even from a constant binding. |

A key path preserves the property's type. Use a [closure](./11-closures.md)
when the selection requires a calculation or additional arguments.

<details>
<summary><strong>Under the hood</strong> · Does following a path just read an offset?</summary>

A path can include a computed getter or setter. A path known at
compile time may be optimized to direct access. A path chosen at
runtime can require indirection. Keep expensive calculations out
of frequently traversed properties unless the cost is clear.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [17. Initialization](./17-initialization.md) · [Contents](./README.md#contents) · [19. Property wrappers](./19-property-wrappers.md) →
