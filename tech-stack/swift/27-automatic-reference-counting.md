<a id="readme-top"></a>

## Automatic reference counting

Who keeps a class instance alive? **Automatic Reference Counting**
(ARC) tracks owning references. As long as one is needed, the
instance stays alive. Two objects can also keep each other alive
long after the rest of the program has lost access to them.

### Strong and weak references

`Team.swift`

```swift
final class Team {
    let name: String
    var captain: Player?

    init(name: String) { self.name = name }
    deinit { print("Released \(name)") }
}

final class Player {
    weak var team: Team?
}

func join(_ player: Player) {
    let team = Team(name: "Blue")
    team.captain = player
    player.team = team
    withExtendedLifetime(team) {
        print(player.team?.name ?? "None") // => Blue
    }
    // => Released Blue
}

let player = Player()
join(player)
print(player.team == nil) // => true
```

`team.captain` holds a strong reference. A strong `player.team`
would close a **retain cycle**. After the local reference goes
away, each instance would still have an owner. The weak link
breaks that cycle and Swift clears it when the team goes away.

`deinit` runs before an instance is deallocated. A weak observation
alone doesn't keep an instance alive. `withExtendedLifetime`
makes the lifetime needed for our first observation explicit.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing the lifetime

| Reference | Keeps the object alive? | After the object goes away |
|---|---|---|
| Strong, the default | Yes | The object stays alive while a strong owner needs it. |
| `weak var` | No | Becomes `nil`. Use an optional. |
| `unowned let` | No | Reading a dangling reference traps. |

Use `unowned` when the design guarantees that the referenced
object outlives every access. For example, a private helper used
only by its owner could refer back to that owner this way. If a
caller can keep the helper independently, prefer `weak` or pass
the owner to the operation.

`Book.swift`

```swift
final class Book {
    let title: String
    private lazy var index = Index(book: self)

    init(title: String) { self.title = title }

    private final class Index {
        unowned let book: Book
        init(book: Book) { self.book = book }
        var heading: String { "Index of \(book.title)" }
    }

    func indexHeading() -> String {
        withExtendedLifetime(self) { index.heading }
    }
}

let book = Book(title: "Plants")
print(book.indexHeading()) // => Index of Plants
```

Only the heading string escapes. The book owns the index and
stays alive for the lookup. A strong back reference would make a
cycle as soon as we created the lazy index. Here the index is a
small example of the lifetime rule. For this heading alone, a
[computed property](./16-properties-and-methods.md) on the book would suffice.

<details>
<summary><strong>Under the hood</strong> · How much work does a reference copy do?</summary>

A new strong owner can require a retain and later a release.
The optimizer can combine or eliminate these operations. Weak
references also require runtime bookkeeping. The end of the
source block isn't a reliable timer for the last release. For
resources with a deadline, expose a close operation and use
[`defer`](./26-error-handling-and-result.md#cleaning-up-on-exit).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Closures that capture their owner

`Preview.swift`

```swift
final class Editor {
    var title = "Draft"
    var preview: (() -> String)?

    func prepare() {
        preview = { [weak self] in self?.title ?? "Closed" }
    }
}

func makePreview() -> (() -> String)? {
    let editor = Editor()
    editor.prepare()
    return editor.preview
}

let preview = makePreview()
print(preview?() ?? "No preview") // => Closed
```

The editor owns the closure. Writing `{ self.title }` would also
let the closure own the editor. Here the preview can outlive the
editor and has a useful fallback.

Use `guard let self else { return }` when the work should stop
if the owner disappeared. A successful binding keeps it alive
for its uses, potentially across an `await`. For a one-shot
callback, another solution is to take it out of storage and clear
the property before invoking it. Choose a strong capture when
finishing the work genuinely requires the owner.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [26. Error handling and Result](./26-error-handling-and-result.md) · [Contents](./README.md#contents) · [28. Copy-on-write](./28-copy-on-write.md) →
