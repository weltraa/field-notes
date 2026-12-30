<a id='top'></a>

## Interfaces

An *interface* names an object type. It describes the members a value
must provide. TypeScript checks those members
[structurally](./05-object-types.md#structural-typing) and removes
the interface when it emits JavaScript.

### Properties and methods

Write `interface` followed by a name and a list of members in braces.
A property specifies a type. A **method signature** specifies the
parameters and return type of a method.

```ts
interface Transform {
  readonly name: string;
  unit?: string;
  apply(value: number): number;
}

const double: Transform = {
  name: "double",
  apply(value) { return value * 2; },
};

double.apply(4); // 8
// double.name = "twice"; // Error: name is read-only
```

`name` is required and read-only. `unit` is optional. The interface
gives the parameter `value` its type in the object literal. The
object supplies the method body.

We can also write `apply: (value: number) => number`. This declares
a function-valued property. With `strictFunctionTypes` <sup>TS 2.6</sup>,
the property form rejects a [callback](./11-functions.md#callbacks)
that accepts only a narrower parameter type. The method form can
allow that assignment.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Call and construct signatures

A **call signature** describes how to call the value itself. A
**construct signature** starts with `new` and describes how to create
an instance. A value can support both operations.

```ts
interface DateFactory {
  (): string;
  new (milliseconds: number): Date;
}

const Clock: DateFactory = Date;

typeof Clock();                // "string"
new Clock(0).getUTCFullYear(); // 1970
```

The first signature describes `Clock()`. The second says that
`new Clock(0)` produces a `Date`. Both signatures use `:` before
the result type. We can declare properties and methods alongside them.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Index signatures

An **index signature** describes properties whose names are unknown
in advance. The key type determines which names it covers. Every
declared property it covers must have a compatible value type.

```ts
interface Counts {
  [key: string]: number;
  total: number;
}

// interface Bad extends Counts { label: string; } // Error: expected number

const counts: Counts = { total: 3, active: 2 };
counts.total;      // 3
counts["active"];  // 2
counts["missing"]; // undefined
```

By default the checker gives `counts["missing"]` type `number`.
Enable `noUncheckedIndexedAccess` <sup>TS 4.1</sup> to include
`undefined` when the index signature alone covers the key. The
declared `total` property keeps type `number`.

- JavaScript [converts numeric keys to strings][keys]. If an interface
  has both string and number index signatures, the numeric result
  type must be assignable to the string result type.
- Symbols and template string patterns <sup>TS 4.4</sup> can also
  serve as index keys. For example, a pattern like
  ``[key: `data-${string}`]: string`` covers keys beginning with `data-`.

[keys]: ../js/09-objects-and-prototypes.md#properties-and-keys

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Extending interfaces

`extends` includes the requirements of one or more existing
object types. The new interface can add members of its own.

```ts
interface Point { x: number; y: number; }
interface Named { name: string; }

interface Marker extends Point, Named {
  color: string;
}

const origin: Marker = { x: 0, y: 0, name: "O", color: "red" };

// interface Bad extends Point { x: string; } // Error: incompatible x
```

A redeclared property must remain compatible with the base type.
The checker reports a conflict at the declaration. An interface
can also extend an object type alias whose members are statically
known. A union of alternatives cannot serve as a base.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Implementing an interface

A [class](./12-classes.md) uses `implements` to check that its
**instances** satisfy an interface. The class supplies the
implementation. TypeScript does not infer the parameter types of
class methods from the `implements` clause.

```ts
interface Reader<T> {
  read(): T;
}

class TextReader implements Reader<string> {
  static readonly kind = "text";
  text: string;

  constructor(text: string) { this.text = text; }
  read() { return this.text; }
}

interface ReaderClass {
  readonly kind: string;
  new (text: string): Reader<string>;
}

const Source: ReaderClass = TextReader;
Source.kind;             // "text"
new Source("ok").read(); // "ok"
```

The [type parameter](./13-generics.md#type-parameters-and-inference)
`T` specifies what `read` returns. Here `implements Reader<string>`
checks that the instance provides a `read` method returning a string.
Assigning the class itself to `Source` checks the **constructor and
static members** against `ReaderClass`. The `implements` clause adds
no members at runtime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Declaration merging

Interfaces with the same name in the same scope contribute members
to one type. This is **declaration merging**.

```ts
interface Settings { width: number; }
interface Settings { dark: boolean; }

const settings: Settings = { width: 80, dark: false };
// const partial: Settings = { width: 80 }; // Error: dark is missing
```

Both properties are required. Repeated data properties must agree
on type and modifiers. Method signatures with the same name form
[overloads](./11-functions.md#overloads). Libraries can use this mechanism to
let consumers extend types in [declaration files](./19-declaration-files.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Interfaces and type aliases

Both forms can describe objects, functions and generic shapes.
Choose an interface for an object type that callers may need to
extend through merging. A [type alias](./06-type-aliases.md) can
name any type expression.

| Goal | `interface` | `type` |
|---|---|---|
| Describe an object | `interface A { x: number }` | `type A = { x: number }` |
| Combine object types | `interface C extends A, B {}` | `type C = A & B` |
| Name a union directly | No | `type C = A \| B` |
| Reopen the same name | Yes | No |

For incompatible members, compare `extends` with
[intersections](./08-unions-and-intersections.md#conflicting-properties).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [06. Type aliases](./06-type-aliases.md) ·
[Contents](./README.md#contents) ·
[08. Unions and intersections](./08-unions-and-intersections.md) →
