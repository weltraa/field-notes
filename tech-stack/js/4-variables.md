<a id="readme-top"></a>

## Variables

A *binding* associates a name with a value. A variable can hold
values of different types over time.

```javascript
let result;     // undefined
result = 42;    // A number
result = "42";  // A string
```

### Declaration and initialization

In `let count = 1;`, the **declaration** creates the binding for
`count`. There is no separate definition step. The **initializer**
supplies `1` as its first value. Writing `count = 2;` later is a
**reassignment**.

| Keyword | Scope inside a function | Initializer required? | Can we reassign it? | Read before the declaration |
|---|---|---|---|---|
| `const` <sup>ES6</sup> | Block | Yes | No | `ReferenceError` |
| `let` <sup>ES6</sup> | Block | No | Yes | `ReferenceError` |
| `var` | Function | No | Yes | `undefined` for a new variable |

Use `const` when the binding stays the same and `let` when we need
to assign a different value. A new `let` or `var` without an
initializer starts with `undefined` once declared.

A named constant can explain what a number in a calculation means.

```javascript
const SECONDS_PER_MINUTE = 60;
let minutes = 2;
minutes = minutes + 1;

const seconds = minutes * SECONDS_PER_MINUTE; // 180
```

#### Syntax

These rules cover standalone declarations. In `for (const item of items)`,
the loop supplies a new value on each iteration.

```ebnf
VariableStatement  ::= "var" Item { "," Item } ";"
LexicalDeclaration ::= "let" Item { "," Item } ";"
                     | "const" Initialized { "," Initialized } ";"
Item               ::= Identifier | Initialized
Initialized        ::= (Identifier | Pattern) "=" Expression
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Identifiers

An *identifier* is a name. JavaScript is **case-sensitive**, so
`itemCount` and `ItemCount` are different names. We usually write
variable names in *camelCase*.

Since ES6, the rules for valid names have used the Unicode
properties `ID_Start` and `ID_Continue`.

| Position | ASCII | Other Unicode characters |
|---|---|---|
| First | `A–Z`, `a–z`, `_`, `$` | Letters and other `ID_Start` characters |
| Following | Any of the above or `0–9` | `ID_Continue`, `\u200C`, `\u200D` |

`café`, `_size` and `price2` are valid names. `2price` starts with a
digit, `unit-price` reads as subtraction and `class` is a reserved word.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Scope and lifetime

A variable's **scope** is the part of the program where we can use
its name. JavaScript looks for the nearest declaration in the
surrounding code. An inner declaration can *shadow* an outer one.

```javascript
const timeUnit = "seconds";

{
  const timeUnit = "minutes";
  console.log(timeUnit); // "minutes"
}

console.log(timeUnit);   // "seconds"
```

| Where do we declare the variable? | Who can use the name? |
|---|---|
| Top level of a classic browser script | Scripts sharing the same global scope |
| Top level of a module <sup>ES6</sup> | Code in that module, with exports available to importers |
| Inside a function | That function and functions nested inside it |
| Inside a block, with `let` or `const` <sup>ES6</sup> | That block and any code nested inside it |

In a classic script, a new global `var` also creates a property on
`globalThis` <sup>ES2020</sup>. Top-level `let` and `const` keep their names separate
from the properties of the global object.

Each call creates fresh local variables. A returned function can keep
using a local variable after the call ends. See [Closures](./6-functions.md#closures).

#### Hoisting and the temporal dead zone

A `var` binding exists from the start of its function. Its initializer
runs only when execution reaches it. This early availability is often
called *hoisting*.

```javascript
function showCount() {
  console.log(count); // undefined
  if (true) {
    var count = 3;
  }
  var count;
  console.log(count); // 3
}

showCount();
```

The `if` block leaves `count` in the function scope. Repeating
`var count;` in that scope leaves its value alone.

A `let` or `const` binding also belongs to its scope from the start.
Until initialization, reading or writing it throws a `ReferenceError`.
We call this interval the **temporal dead zone** <sup>ES6</sup>.

```javascript
const price = 5;
{
  // console.log(price); // ReferenceError, the inner price is still uninitialized
  const price = 8;
  console.log(price);    // 8
}
```

<details>
<summary><strong>Under the hood</strong> · Why does the first lookup fail when an outer <code>price</code> exists?</summary>

JavaScript sets up the inner `price` as soon as we enter the block.
A lookup stops at the **first matching name**, even while that
binding is still uninitialized.

Uncomment the first `console.log(price)` and we get a `ReferenceError`.
Now remove `const price = 8;`. Both calls reach the outer `price` and
print `5`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Destructuring

A *destructuring pattern* <sup>ES6</sup> picks values from an iterable by
position or from an object by key. We can rename a property as
we read it, set a default or collect remaining elements with `...`.

```javascript
const [first, , third, ...rest] = [10, 20, 30, 40, 50];
first; // 10
third; // 30
rest;  // [40, 50]

const order = { id: 7, quantity: 0 };
const { id: orderId, quantity = 1, unit = "kg" } = order;
orderId;  // 7
quantity; // 0
unit;     // "kg"
```

A default applies only when the extracted value is `undefined`.
The value `0` survives, as would `false`, `""` or `null`.

To assign to existing variables, leave out the declaration. Wrap
an object assignment in parentheses if it starts the statement.

```javascript
let left = 1, right = 2;
[left, right] = [right, left]; // left is 2, right is 1
({ left } = { left: 9 });     // left is 9
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Pitfalls

- **Can we change a constant?** With `const cart = [];`, `cart.push(5)`
  changes the array. Assigning `cart = [];` throws a `TypeError`.
- **Can we reuse a name?** Declaring `let` or `const` twice with the
  same name in one block is a `SyntaxError`.
- **What if we skip the declaration?** In strict mode, assigning to an
  unknown name throws a `ReferenceError`. In a non-strict script it
  can accidentally create a global property.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Expressions and operators](./3-expressions.md) · [Contents](./README.md#contents) · [5. Control flow](./5-control-flow.md) →
