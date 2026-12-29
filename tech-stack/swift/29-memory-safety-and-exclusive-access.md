<a id="readme-top"></a>

## Memory safety and exclusive access

A function that updates a variable needs to see it in a consistent
state. Swift enforces **exclusive access** while the update is in
progress. Two accesses conflict when they overlap in time, touch
the same storage and at least one modifies it.

### Reading and writing an argument

`Increase.swift`

```swift
func increase(_ value: inout Int, by step: Int) {
    value += step
}

var count = 4
increase(&count, by: count)
print(count) // => 8
```

The ordinary argument reads `count` before the long-term write
access begins. The `inout` access lasts for the call. Reaching
back into the same variable from the function body or a callback
during that access would conflict.

| Overlapping accesses to the same storage | Allowed? |
|---|---|
| Two reads | Yes |
| Read and modify | No |
| Two modifications | No, even when both would write the same value. |

<details>
<summary><strong>Under the hood</strong> · Is <code>inout</code> a pointer?</summary>

The language describes `inout` as reading a value into a parameter
and writing the result back at the end. With a computed property,
the getter and setter can do real work. A property observer can
run on writeback even if the function left the value unchanged.

The compiler can let the callee work directly in the original
storage when the behavior permits it. A pointer obtained during
the call cannot be kept for a later access.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Swapping elements

`Swap.swift`

```swift
var spaces = ["free", "full"]
// swap(&spaces[0], &spaces[1]) // Error. Overlapping access to spaces.
spaces.swapAt(0, 1)
print(spaces) // => ["full", "free"]
```

The two positions differ, but two modifying subscript accesses
can both require exclusive access to the whole array. `swapAt`
performs the operation with one mutable access. A `mutating`
method on a structure also takes a long-term write access to
`self`. Avoid passing another `inout` alias to it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Separate stored properties

`Balances.swift`

```swift
struct Balances {
    var left: Int
    var right: Int
}

func exchange() {
    var amounts = Balances(left: 3, right: 7)
    swap(&amounts.left, &amounts.right)
    print(amounts.left, amounts.right) // => 7 3
}

exchange()
```

The compiler can prove that these stored properties of a local
structure are separate. This reasoning has restrictions. The
variable is local, both properties are stored and no escaping
closure captures the variable. A pair of computed properties
could update the same underlying field.

Some conflicts are diagnosed at compile time. Others, especially
through aliases to class properties or captured variables, can
require a runtime check that traps on conflict. To avoid either,
read a snapshot first or make one operation responsible for the
whole update.

**Does exclusivity make an update thread-safe?** These conflicts
can happen in one task. Sharing mutable state between tasks also
requires [data-race safety](./34-actors-and-sendable.md). See the language guide on
[memory safety](https://docs.swift.org/latest/documentation/the-swift-programming-language/memorysafety/).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [28. Copy-on-write](./28-copy-on-write.md) · [Contents](./README.md#contents) · [30. Ownership and noncopyable types](./30-ownership-and-noncopyable-types.md) →
