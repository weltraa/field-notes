<a id="readme-top"></a>

## Buffers and spans

A packet has a four-byte header. The rest of the packet can be
much larger. How can we inspect either part without making another
array just to pass the bytes to a function?

### Fixed and borrowed storage

`Header.swift`

```swift
func startsWithOK(_ bytes: Span<UInt8>) -> Bool {
    bytes.count >= 2 && bytes[0] == 79 && bytes[1] == 75
}

func inspect() {
    let header: InlineArray<4, UInt8> = [79, 75, 0, 1]
    let packet: [UInt8] = [79, 75, 0, 1, 3, 4]
    print(startsWithOK(header.span)) // => true
    print(startsWithOK(packet.span)) // => true
    print(startsWithOK([79].span)) // => false
}

inspect()
```

The count is part of the `InlineArray` type. Its elements live
inline in the value. A `Span` is a nonowning, contiguous view
with bounds checks. It can describe storage of different lengths.
The count check comes before either read.

For a writable view, keep the borrow inside the operation that
needs it.

`Patch.swift`

```swift
func mark(_ bytes: consuming MutableSpan<UInt8>) {
    guard !bytes.isEmpty else { return }
    bytes[0] = 1
}

var packet: [UInt8] = [0, 2, 3]
mark(packet.mutableSpan)
print(packet) // => [1, 2, 3]
```

`mark` consumes the temporary view. The caller keeps the array
and can read the change after the call. `mutableSpan` has a
mutating getter. We don't pass `&packet.mutableSpan` because that
would also require writing the view back to the property.
The array may need to separate [shared storage](./28-copy-on-write.md) first.

<details>
<summary><strong>Under the hood</strong> · What prevents a dangling span?</summary>

`Span` is **nonescapable** (`~Escapable`). The compiler checks its
lifetime dependencies. A function can't create a local array and
return a span that outlives the array. It can work with a borrowed
view for as long as the source permits.

This restriction is independent of [copyability](./30-ownership-and-noncopyable-types.md). Copying
a span copies a view with the same lifetime constraints. It
doesn't duplicate the elements or extend the owner's lifetime.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Storing noncopyable elements

`Badges.swift`

```swift
struct Badge: ~Copyable {
    let number: Int
}

func checkBadges() {
    var badges = UniqueArray<Badge>()
    badges.append(Badge(number: 7))
    badges.append(Badge(number: 9))

    for badge in badges {
        print(badge.number)
        // => 7
        // => 9
    }
    print(badges.count) // => 2
}

checkBadges()
```

`UniqueArray` owns a growable buffer and is itself noncopyable.
Its [`Iterable`](./25-sequences-and-collections.md#writing-an-iterator) conformance lets us borrow
each badge during the loop. We can't consume the badge through
that loan. Buffer growth can still allocate and move elements.

| Need | Start with | Cost to consider |
|---|---|---|
| Independent, resizable snapshots | `Array` | [Separation on write](./28-copy-on-write.md) |
| One owner, resizable storage | `UniqueArray` | Allocation and growth, no implicit snapshot |
| Small, fixed count | `InlineArray` | Copying a copyable value can copy every element. |
| A temporary contiguous read | `Span` | Source must stay valid. |
| Temporary writable access | `MutableSpan` | [Exclusive access](./29-memory-safety-and-exclusive-access.md) to the storage |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A pointer boundary

`Bytes.swift`

```swift
let bytes: [UInt8] = [10, 20, 30]
let result = bytes.withUnsafeBufferPointer { buffer in
    buffer.reduce(0) { $0 + Int($1) }
}
print(result) // => 60
```

Use a scoped buffer pointer when an external interface needs one.
Here ordinary `reduce` on the array would be simpler. The pointer
is valid only during the closure. Never save or return its base
address. An empty buffer can have a nil base address. For a mutable
buffer, access it through the closure parameter throughout the loan.

Prefer the checked view when the operation can use it. A pointer
can outlive its storage if we break the contract, even when the
code passes the type checker.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [30. Ownership and noncopyable types](./30-ownership-and-noncopyable-types.md) · [Contents](./README.md#contents) · [32. Async and await](./32-async-and-await.md) →
