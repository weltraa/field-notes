<a id='top'></a>

## Variables

A **binding** associates a name with a value. A variable can hold values
of different types over time.

### Declaration and initialization

In `let n = 3;`, the **declaration** introduces `n` and the **initializer**
supplies its first value. A later `n = "three";` reassigns the binding.

| Keyword | Scope inside a function | Initializer required? | Reassign? |
|---|---|---|---|
| `const` <sup>ES6</sup> | Block | Yes | No |
| `let` <sup>ES6</sup> | Block | No | Yes |
| `var` | Function | No | Yes |

Prefer `const` for a fixed binding and `let` when the binding changes.
A new `let` or `var` without an initializer holds `undefined` once the
declaration runs.

```js
const nums = [1, 2];
nums.push(3); // nums now contains [1, 2, 3]
```

The array can change. Assigning `nums = []` would reassign the binding
and throw a `TypeError`.

These simplified rules cover standalone declarations. A destructuring
pattern needs an initializer, even with `let` or `var`.

```ebnf
VariableStatement  ::= "var" Item { "," Item } ";"
LexicalDeclaration ::= "let" Item { "," Item } ";"
                     | "const" Initialized { "," Initialized } ";"
Item               ::= Identifier | Initialized
Initialized        ::= (Identifier | Pattern) "=" AssignmentExpression
```

In `for (const n of nums)`, the loop supplies a value for a fresh
binding on each iteration.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Identifiers

Names are **case-sensitive**. `startTime` and `StartTime` are distinct.
Variable names commonly use *camelCase*.

| Position | Allowed characters |
|---|---|
| First | Unicode `ID_Start` characters, including letters, plus `_` and `$`. |
| Later | Unicode `ID_Continue`, `$`, `\u200C` and `\u200D`. |

Digits can follow the first character, as in `x2`. A hyphen in
`start-time` means subtraction. Reserved words such as `class` cannot
serve as variable names.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Scope and lifetime

**Scope** determines where a name is visible. JavaScript searches the
enclosing scopes from the inside out. A closer declaration **shadows**
an outer one with the same name.

- Classic browser scripts on the same page can share global bindings.
  A new top-level `var` creates a property on `globalThis`
  <sup>ES2020</sup>. Top-level `let` and `const` bindings stay separate
  from global object properties.
- Top-level declarations in a module belong to that module. Other
  modules can import its exports.
- Each function call creates fresh local bindings. A nested function
  can retain access to them after the call ends through a **closure**.
- Within a block, `let` and `const` are visible to nested code.
  Redeclaring either name in the same scope is a `SyntaxError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Hoisting and the temporal dead zone

A new local `var` binding starts as `undefined` when the function begins.
Its initializer runs when execution reaches it. This early availability
is called **hoisting**. Repeating `var n;` keeps the current value.

```js
function read() {
  const before = n;
  var n = 3;
  return [before, n];
}

read(); // [undefined, 3]
```

A `let` or `const` binding belongs to its scope from the start. The
interval before initialization is its **temporal dead zone**. Reading
or writing the name then throws a `ReferenceError`. Lookup stops at
the inner binding even when an outer binding is already initialized.

```js
const n = 1;
{
  // Reading n here would throw a ReferenceError.
  const n = 2;
  n; // 2
}
n; // 1
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Destructuring

A **destructuring pattern** <sup>ES6</sup> extracts values from an
iterable by position or from an object by key. A gap skips a position.
A final `...` collects the remaining values.

```js
const [first, , third, ...rest] = [1, 2, 3, 4, 5];
first; // 1
third; // 3
rest;  // [4, 5]

const { x: left, y = 1, z = 2 } = { x: 3, y: 0 };
left; // 3
y;    // 0
z;    // 2
```

`x: left` binds the value of `x` to the name `left`. Defaults apply only
to `undefined`, so `0`, `false`, `""` and `null` keep their values.

Object rest <sup>ES2018</sup> collects the remaining enumerable own
properties in a new object.

```js
const { id, ...point } = { id: 1, x: 3, y: 4 };
point; // { x: 3, y: 4 }
```

To assign to existing variables, omit the declaration. Wrap an object
assignment in parentheses when it starts a statement.

```js
let x = 1, y = 2;
[x, y] = [y, x]; // x is 2, y is 1
({ x } = { x: 3 }); // x is 3
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [04. Strings and regular expressions][previous] ·
[Contents](./README.md#contents) ·
[06. Expressions and operators](./06-expressions-and-operators.md) →

[previous]: ./04-strings-and-regular-expressions.md
