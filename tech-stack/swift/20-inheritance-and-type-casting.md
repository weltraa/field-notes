<a id="readme-top"></a>

## Inheritance and type casting

A library has several kinds of loan. Some have a shorter borrowing
period. **Inheritance** lets a subclass specialize what a class
already provides.

### Overriding behavior

`Loans.swift`

```swift
class Loan {
    var days: Int { 14 }

    func label() -> String {
        "\(days) days"
    }
}

final class ExpressLoan: Loan {
    override var days: Int { 3 }

    override func label() -> String {
        "Express, " + super.label()
    }
}

let loans: [Loan] = [Loan(), ExpressLoan()]
for loan in loans {
    print(loan.label())
    // => 14 days
    // => Express, 3 days
}
```

`ExpressLoan` inherits from `Loan`. `override` lets the compiler
verify that a matching member exists. `super.label()` starts with
the superclass implementation. Its read of `days` still sees
the express loan's override.

| Modifier | Use it to |
|---|---|
| `final class` | Prevent subclassing. |
| `final func` | Prevent further overrides of one method. |
| `class func` | Define a type method that can be overridden. |
| `static func` | Define a type method that can't be overridden. |
| `open` | Permit [external subclassing or overriding](./36-modules-and-access-control.md#access-levels). |

<details>
<summary><strong>Under the hood</strong> · Which method does the loop call?</summary>

The static type of `loan` is `Loan`. **Dynamic dispatch** chooses
the override for the actual instance. Swift can use a class method
table and an indirect call. If the optimizer can prove the target,
it can replace the lookup with a direct call and possibly inline it.

Choose `final` when further specialization would violate the design.
It's a restriction on the API even if the generated code is identical.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a type

`Catalog.swift`

```swift
class Item {}
final class Book: Item {
    let pages = 80
}

let book = Book()
let item = book as Item
print(item is Book) // => true
print(type(of: item) == Book.self) // => true

let catalog = [item, Item()]
for entry in catalog {
    if let volume = entry as? Book {
        print(volume.pages) // => 80
    }
}
```

| Expression | Result |
|---|---|
| `book as Item` | Upcast to a known superclass. The instance keeps its identity. |
| `item is Book` | A Boolean answer |
| `item as? Book` | An optional reference when the cast can fail |
| `item as! Book` | The reference or a runtime trap |

The expression `type(of: item)` gives us the dynamic type. Write
`Book.self` for the type as a value and `Book.Type` for the type
of that value. This is called a **metatype**.

Use `as?` when we need the result. There's no need to perform an
`is` test first. For converting a number, use a
[numeric initializer](./3-numbers-and-conversions.md), such as `Double(count)`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Mixing types

`Fields.swift`

```swift
let fields: [Any] = ["shelf", 4, false]
for field in fields {
    switch field {
    case let number as Int: print(number) // => 4
    default: break
    }
}
```

`Any` can hold unrelated ordinary values, including functions.
`AnyObject` represents a class instance. At a loosely typed
boundary, cast once and give the rest of the program a specific type.

A fixed family of alternatives often fits an [enum](./13-enumerations.md). For
different types that perform one operation, use a [protocol](./21-protocols-and-extensions.md).
Inherit when a subclass can honor the full contract of its base
class. Prefer storing a configurable loan period if only data varies.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [19. Property wrappers](./19-property-wrappers.md) · [Contents](./README.md#contents) · [21. Protocols and extensions](./21-protocols-and-extensions.md) →
