<a id="readme-top"></a>

## Structures and classes

Two editors start with the same draft. Should a change by one
appear in the other's copy? That question helps us choose between
a value and a shared object.

### Copying a value

`Draft.swift`

```swift
struct Draft {
    var title: String
    var tags: [String]
}

let original = Draft(title: "Rivers", tags: ["water"])
var revision = original
revision.title = "Lakes"
revision.tags.append("map")

print(original.title, original.tags) // => Rivers ["water"]
print(revision.title, revision.tags) // => Lakes ["water", "map"]
```

A **structure** is a value type. Assigning this draft copies its
value. We can update `revision` independently. We can't assign
to `original.title` because `original` is a constant, even though
`title` is a `var`. [Enums](./13-enumerations.md), arrays, strings, sets and
dictionaries are value types too.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sharing an instance

`Notebook.swift`

```swift
final class Notebook {
    var pages = 0
}

let first = Notebook()
let alias = first
let second = Notebook()
alias.pages += 1

print(first.pages, second.pages) // => 1 0
print(first === alias) // => true
print(first === second) // => false
```

A **class** is a reference type. Copying a reference gives us
another way to reach the same instance. `let` prevents rebinding
`alias`. The instance still has a writable property.

Use `===` to ask whether two references point to the same object.
`==` asks whether values compare equal according to
[`Equatable`](./21-protocols-and-extensions.md#standard-library-protocols). Two different
objects can have equal contents. Mark a class `final` when its
design doesn't call for [subclassing](./20-inheritance-and-type-casting.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### References inside a value

`Contributors.swift`

```swift
final class Author {
    var name = "Ada"
}

struct Article {
    var title: String
    let author: Author
}

let first = Article(title: "Rain", author: Author())
var second = first
second.title = "Snow"
second.author.name = "Jo"

print(first.title, first.author.name) // => Rain Jo
print(second.title, second.author.name) // => Snow Jo
```

Copying the article copies each stored property according to its
own rules. Both articles point to the same author. For historical
bylines, store a name or an immutable author snapshot in each
article. For a live directory, sharing the author may be exactly
what we want.

<details>
<summary><strong>Under the hood</strong> · Does a structure always live on the stack?</summary>

Swift specifies the effects of copying a value or a reference.
A structure can be local, part of a heap object, stored inside a
collection or optimized away. Its array may share a buffer until
[a write](./28-copy-on-write.md). A copied reference may require [ARC](./27-automatic-reference-counting.md) work.

Choose by the behavior the caller needs. A large value may be
expensive to copy. Sharing a mutable object can add lifetime and
[synchronization](./34-actors-and-sendable.md) costs.

</details>

Start with a structure for a record, an enum for a choice and a
class when identity or shared lifetime matters. Use an actor for
shared mutable state that needs isolation across tasks.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [14. Pattern matching](./14-pattern-matching.md) · [Contents](./README.md#contents) · [16. Properties and methods](./16-properties-and-methods.md) →
