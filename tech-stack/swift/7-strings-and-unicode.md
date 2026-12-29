<a id="readme-top"></a>

## Strings and Unicode

How long is `"café"`? A reader sees four characters. A file stores
a sequence of bytes. Swift lets us choose which unit to count.

### Writing text

`Label.swift`

```swift
let item = "tea"
let label = """
    Item: \(item)
    Price: $3
    """
print(label)
// => Item: tea
// => Price: $3
print(#"Use "\n" after \#(item)"#) // => Use "\n" after tea
```

The closing triple quotes set the indentation removed from each
line. With `#` delimiters, ordinary backslashes and quotes can
appear literally. Use `\#(...)` to interpolate inside that string.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Characters and encodings

A `Character` represents one extended grapheme cluster, a group of
Unicode scalars that we treat as a single character.

`Accents.swift`

```swift
let composed = "caf\u{E9}"
let combined = "cafe\u{301}"

print(composed == combined) // => true
print(combined.count, combined.unicodeScalars.count) // => 4 5
print(composed.utf8.count, combined.utf8.count) // => 5 6
print(composed.utf8.elementsEqual(combined.utf8)) // => false
print("🌱".count, "🌱".utf16.count, "🌱".utf8.count) // => 1 2 4
```

| View | Unit | Use it for |
|---|---|---|
| `text` | `Character` | Iterating over user input |
| `text.unicodeScalars` | Unicode scalar | Inspecting individual accents or symbols |
| `text.utf8` | 8-bit code unit | A UTF-8 file or byte limit |
| `text.utf16` | 16-bit code unit | An interface that specifies UTF-16 offsets |

String equality recognizes canonical equivalence. The two ways
of spelling `é` compare equal even though the bytes differ. Use
`String(decoding: bytes, as: UTF8.self)` to replace malformed input
or `String(validating: bytes, as: UTF8.self)` to reject it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Indices and substrings

`Tag.swift`

```swift
let line = "🌱:basil"
if let colon = line.firstIndex(of: ":") {
    let plant = line[line.index(after: colon)...]
    print(line[..<colon]) // => 🌱
    print(String(plant)) // => basil
}
print(line.prefix(1)) // => 🌱
```

`String.Index` identifies a position. Start at `startIndex`, use
`index(after:)` to advance and stop before `endIndex`. To limit
the distance, use `index(_:offsetBy:limitedBy:)`. It can return
`endIndex`, a valid slice boundary that has no character to read.

<details>
<summary><strong>Under the hood</strong> · Why can't we ask for <code>line[2]</code>?</summary>

A character can take many bytes. Finding the next boundary can
require examining several scalars. `count` can take linear time.
Repeatedly advancing from the start in a loop can turn one scan
into quadratic work. Iterate over `line` or `line.indices` once.

A `Substring` can share the original string's storage. Slice while
parsing, then make a `String` of the small part we intend to keep.
This allows the large input buffer to be released.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Splitting and matching

`Code.swift`

```swift
let row = "A12,,7"
let fields = row.split(separator: ",", omittingEmptySubsequences: false)
print(fields.count) // => 3
if let code = fields.first, let match = code.wholeMatch(of: /([A-Z])([0-9]+)/) {
    print(match.1, match.2) // => A 12
}
```

`split` normally omits empty fields. Keep them when column numbers
matter. Use `wholeMatch` to validate the entire field and
`firstMatch` to search inside it. For quoted fields with embedded
commas, use a parser that understands the file format.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Optionals](./6-optionals.md) · [Contents](./README.md#contents) · [8. Arrays and slices](./8-arrays-and-slices.md) →
