<a id="readme-top"></a>

## Data types

JavaScript has **seven primitive types** and **one non-primitive type**.

| Category | Types |
|---|---|
| Primitive | [`undefined` and `null`](#the-undefined-and-null-types), [`boolean`](#the-boolean-type), [`number`](#the-number-type), [`bigint`](#the-bigint-type), [`string`](#the-string-type), [`symbol`](#the-symbol-type) |
| Non-primitive | [`object`](#the-object-type) |

Adding `symbol` <sup>ES6</sup> brought the number of primitive types to six.
The seventh, `bigint` <sup>ES2020</sup>, lets us represent integers such as
`9007199254740993n` exactly.

A **primitive value** is immutable. Reassigning a variable changes
which value it holds. An **object** has its own identity, and we can
usually change its properties. Arrays and functions are objects too.

Two results of `typeof` can be misleading. For historical reasons,
`typeof null` returns `"object"`, even though `null` is a primitive.
For a function, `typeof` returns `"function"`. A function is an object
we can call.

### The `undefined` and `null` types

Each type has a single value. Reading a missing property gives us
`undefined`. We often use `null` to say explicitly that something
is absent.

```javascript
const user = { manager: null };

user.manager;         // null
user.nickname;        // undefined
"manager" in user;    // true
"nickname" in user;   // false
```

A property can also hold `undefined` explicitly. Use `in` to check
whether the key exists or `Object.hasOwn(user, "nickname")` <sup>ES2022</sup>
to check only the object's own properties.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The `boolean` type

A *boolean* has two possible values, `true` and `false`. Comparisons
produce booleans. `Boolean(value)` shows how a condition will treat
the value.

```javascript
3 < 5;            // true
Boolean("");      // false
Boolean("false"); // true
```

See [truthiness](./3-expressions.md#truthiness-and-short-circuiting)
for the values that count as false. JavaScript leaves the physical
storage of booleans, `null` and `undefined` to the engine.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The `number` type

The `number` type uses the **64-bit double-precision binary floating-point
format** (binary64) defined in IEEE 754-2008.

#### Values and limits

| Property | Value | JavaScript constant |
|---|:---:|---|
| Maximum finite value | $2^{1024} - 2^{971}$ ($\approx 1.80 \times 10^{308}$) | `Number.MAX_VALUE` |
| Minimum positive value | $1 / 2^{1074}$ ($\approx 4.94 \times 10^{-324}$) | `Number.MIN_VALUE` |
| Minimum positive normal | $1 / 2^{1022}$ ($\approx 2.23 \times 10^{-308}$) | — |
| Smallest safe integer | −9,007,199,254,740,991 ($-2^{53} + 1$) | `Number.MIN_SAFE_INTEGER` <sup>ES6</sup> |
| Largest safe integer | 9,007,199,254,740,991 ($2^{53} - 1$) | `Number.MAX_SAFE_INTEGER` <sup>ES6</sup> |
| Precision of normal numbers | 53 significant bits | — |
| Gap from 1 to the next larger number | $1 / 2^{52}$ ($\approx 2.22 \times 10^{-16}$) | `Number.EPSILON` <sup>ES6</sup> |
| Signed zeros | `+0`, `-0` | — |
| Positive infinity | `Infinity` | `Number.POSITIVE_INFINITY` |
| Negative infinity | `-Infinity` | `Number.NEGATIVE_INFINITY` |
| Not-a-Number | `NaN` | `Number.NaN` |

- `+0` is **positive zero**. We get it when we write `0`.
- `-0` is **negative zero**. Multiplying `0` by `-1` gives us `-0`.
  - **Why keep the sign?** A negative result can be so close to zero
    that it rounds to zero. For instance, `-Number.MIN_VALUE / 2` gives
    `-0`. The sign tells us which side of zero we came from.
- `Infinity` is **positive infinity**. It is greater than every finite
  number. For instance, `1 / 0` gives us `Infinity`.
- `-Infinity` is **negative infinity**. It is less than every finite
  number. For instance, `-1 / 0` gives us `-Infinity`.
  - **Why two infinities?** A result can be too large in either
    direction. Doubling `Number.MAX_VALUE` gives `Infinity`. Doubling
    `-Number.MAX_VALUE` gives `-Infinity`, so we still know the result
    was negative.
- `NaN` stands for **Not-a-Number**. We get it when an operation has
  no defined numeric result, as in `0 / 0`.

#### Literals

Binary (`0b`) and octal (`0o`) prefixes <sup>ES6</sup> specify the base.
Numeric separators (`_`) <sup>ES2021</sup> make long numbers easier to read.

```javascript
42;          // Decimal
3.14;        // Fractional
1e3;         // Scientific notation
0b1010;      // Binary
0o12;        // Octal
0xFF;        // Hexadecimal
1_000_000;   // Numeric separator

NaN;         // Global identifier for Not-a-Number
Infinity;    // Global identifier for positive infinity (+∞)
+Infinity;   // Same value as Infinity
-Infinity;   // Negative infinity (−∞)

0;           // Positive zero
+0;          // Same value as 0
-0;          // Negative zero
```

#### Operations and conversions

Integers and fractions such as `3` and `3.5` both have type `number`.
See [arithmetic](./3-expressions.md#arithmetic) for division and
truncation. The safe integer test below uses the exponentiation
operator (`**`) <sup>ES2016</sup> to calculate its argument.

| What do we need? | Expression | Result |
|---|---|---|
| Convert the entire string | `Number("12.5")` | `12.5` |
| Reject trailing text | `Number("12px")` | `NaN` |
| Read a leading integer in base 10 | `parseInt("12px", 10)` | `12` |
| Read a leading decimal number | `parseFloat("12.5kg")` | `12.5` |
| Test for a finite number <sup>ES6</sup> | `Number.isFinite("12")` | `false` |
| Test for an integer <sup>ES6</sup> | `Number.isInteger(3.0)` | `true` |
| Test for a safe integer <sup>ES6</sup> | `Number.isSafeInteger(2 ** 53)` | `false` |
| Keep two decimal places | `(2.5).toFixed(2)` | `"2.50"` |
| Keep three significant digits | `(12.34).toPrecision(3)` | `"12.3"` |
| Write in base 16 | `(255).toString(16)` | `"ff"` |

The last three methods return **strings**. Format the result when
we display it, after the calculation. The template literal <sup>ES6</sup> below
inserts the formatted price into the output.

```javascript
const total = 3 * 2.5;
console.log(`Total: $${total.toFixed(2)}`); // Total: $7.50
```

#### Pitfalls

Although `+0` and `-0` compare equal, `1 / +0` gives `Infinity` while
`1 / -0` gives `-Infinity`. Dividing zero by zero gives `NaN`, which
is itself a value of the `number` type. Use `Number.isNaN()` <sup>ES6</sup>
to recognize it.

```javascript
0.1 + 0.2;               // 0.30000000000000004
NaN === NaN;             // false
Number.isNaN(NaN);       // true
Number("");              // 0
Number(undefined);       // NaN
2 ** 53 === 2 ** 53 + 1; // true
```

Many decimal fractions need rounding in binary. When comparing
measurements, choose a tolerance that makes sense for their scale
and precision.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The `bigint` type

Use `bigint` <sup>ES2020</sup> for **exact integers** that can exceed the safe range
of `number`.

#### Values and limits

Both positive and negative integers are allowed. There is no fixed
bit width. The engine and available memory limit the size in practice.

#### Literals

Append `n` to an integer literal or pass a string to `BigInt()`.

```javascript
const id = 9007199254740993n;
BigInt("9007199254740993") === id; // true
BigInt(9007199254740993) === id;   // false
```

In the last line, the `number` literal has already lost precision
by the time `BigInt()` receives it.

#### Operations and conversions

| Expression | Result |
|---|---|
| `id + 1n` | `9007199254740994n` |
| `-7n / 2n` | `-3n` |
| `String(id)` | `"9007199254740993"` |
| `Number(id)` | `9007199254740992` |
| `1n === 1` | `false` |

#### Pitfalls

Division discards the fractional part. Dividing by `0n` throws a
`RangeError`. Mixing numeric types in arithmetic, as in `1n + 1`,
throws a `TypeError`. Convert both operands to the same type first.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The `string` type

The `string` type represents text as an **ordered sequence of UTF-16
code units**. Each *code unit* is an unsigned 16-bit integer.

#### Values and limits

| Property | Value |
|---|---|
| Empty string | `""` (length 0) |
| Length | Number of UTF-16 code units |
| First and last indices of a nonempty string | `0` and `length - 1` |
| Range of a code unit | 0 to 65,535 (`0x0000` to `0xFFFF`) |
| Maximum length in ECMAScript <sup>ES6</sup> | 9,007,199,254,740,991 ($2^{53} - 1$) code units |

A JavaScript engine may impose a lower limit.

JavaScript uses strings even for a single character. The length tells
us where the text ends. A zero code unit can occur inside it, so
`"a\0b".length` is `3`.

Strings are **immutable**. Assigning a string to another variable
copies the value. Changing one variable leaves the other alone.

```javascript
const original = "café";
let copy = original;
copy = copy.toUpperCase();
copy;     // "CAFÉ"
original; // "café"
```

#### Literals

Template literals <sup>ES6</sup> use backticks and can insert expressions with
`${...}`. A braced Unicode escape such as `\u{1F600}` <sup>ES6</sup> lets us
write a whole code point.

```javascript
'café';                // Single quotes
"café";                // Double quotes
`café`;                // Template literal
`${2 + 3} cups`;       // "5 cups"
"one\ntwo";            // A line break between the words
"She said \"Hi\"";     // Double quotes inside a string
"caf\u00E9";           // "café" using a Unicode escape
"\u{1F600}";           // "😀" using one code point
"\uD83D\uDE00";        // "😀" using two UTF-16 code units
```

#### Operations and conversions

For these examples, let `word` be the string `"café"`.

| Operation | Expression | Result |
|---|---|---|
| Length | `word.length` | `4` |
| First code unit | `word[0]` | `"c"` |
| Last code unit | `word[word.length - 1]` | `"é"` |
| Concatenation | `word + "!"` | `"café!"` |
| Search | `word.includes("fé")` <sup>ES6</sup> | `true` |
| Extraction | `word.slice(2, 4)` | `"fé"` |
| Uppercase | `word.toUpperCase()` | `"CAFÉ"` |
| Convert to a string | `String(42)` | `"42"` |
| Convert to a number | `Number("42")` | `42` |

<details>
<summary><strong>Under the hood</strong> · How can a primitive string have methods?</summary>

When we write `"café".toUpperCase()`, JavaScript looks up the
method as if it had temporarily wrapped the string in an object.
This is called *boxing*. The method lives on `String.prototype`,
so strings can share it.

```javascript
"café".toUpperCase === String.prototype.toUpperCase; // true
typeof "café";                                      // "string"
```

An engine can skip creating the temporary object as long as we
observe the same behavior.

</details>

#### Pitfalls

**Are we working with text or numbers?** When we add a number to a
string, `+` converts the number to text and joins the two strings.
When both operands are strings, `<` compares their UTF-16 code units
from left to right.

```javascript
"2" + 3;                    // "23"
Number("2") + 3;            // 5
"10" < "2";                 // true, since "1" comes before "2"
Number("10") < Number("2"); // false
```

**Why does `"😀".length` give us `2`?** The `length` property counts
**code units**. Unicode assigns each encoded character a number called
a *code point*. UTF-16 uses one or two code units per code point.
What we see as one character can also combine several code points.

| String `s` | Code units (`s.length`) | Code points (`[...s].length`) | What we see |
|---|:---:|:---:|:---:|
| `"é"` | 1 | 1 | é |
| `"e\u0301"` | 2 | 2 | é |
| `"😀"` | 2 | 1 | 😀 |

Indexing reads one code unit at a time. Both `for...of` and array
spread (`...`) <sup>ES6</sup> read one code point at a time.

**Why can two strings look the same and still compare unequal?** We can write
`é` as one code point or as `e` followed by a combining accent.
Strict equality (`===`) compares the exact sequence of code units.

```javascript
"é" === "e\u0301";               // false
"é" === "e\u0301".normalize();   // true
"é".localeCompare("e\u0301");    // 0
```

By default, `normalize()` <sup>ES6</sup> returns a string in **Normalization Form C**
(NFC). In this example, it combines the letter and accent into `é`.
Even in an NFC source file, a Unicode escape can produce a different
sequence, as in `"e\u0301"`.

For language-sensitive comparisons, use `localeCompare()`. Since ES6,
it must return `0` for canonically equivalent spellings like these.

**How do two code units form one code point?** The code point for
`😀` is `0x1F600`, too large for one 16-bit unit. UTF-16 uses a
*surrogate pair*, a high surrogate immediately followed by a low one.

| Code unit | Range |
|---|---|
| Single unit outside the surrogate range | `0x0000` to `0xD7FF` or `0xE000` to `0xFFFF` |
| High surrogate (first) | `0xD800` to `0xDBFF` |
| Low surrogate (second) | `0xDC00` to `0xDFFF` |

`charCodeAt()` reads one code unit. Starting at the first unit of a
pair, `codePointAt()` <sup>ES6</sup> combines both units for us.

```javascript
const high = "😀".charCodeAt(0); // 0xD83D
const low = "😀".charCodeAt(1);  // 0xDE00

0x10000 + (high - 0xD800) * 0x400 + (low - 0xDC00); // 0x1F600
"😀".codePointAt(0);                                // 0x1F600
```

Outside the surrogate range, a code unit has the same numeric value
as its code point. JavaScript also allows **unpaired surrogates**.
For instance, `"\uD83D".codePointAt(0)` returns `0xD83D`, even though
the string is ill-formed UTF-16.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The `symbol` type

A *symbol* <sup>ES6</sup> is a **unique, immutable value**. In JavaScript, the key of
an object property can be either a string or a symbol.

#### Values and limits

Suppose a book already has an `id`. How can we add our own catalog
number without overwriting it?

```javascript
const catalogId = Symbol("id");
const book = { id: 42, [catalogId]: "B-17" };

book.id;         // 42
book[catalogId]; // "B-17"
```

The computed property name `[catalogId]` <sup>ES6</sup> uses the value of
`catalogId` as the key. The string `"id"` and the symbol are
**two different keys**.

Each symbol has its own **identity**. Its optional *description* helps
us recognize it while debugging. The specification calls this internal
value `[[Description]]`. It is a string or `undefined`.

We can test whether two symbols are equal, but symbols have no
**natural order**. There is no smallest or largest symbol.

#### Literals

JavaScript has **no symbol literal**. Each call to `Symbol()` creates
a new symbol, even when we reuse the same description.

```javascript
Symbol();         // A new symbol without a description
Symbol("id");     // A new symbol with the description "id"
Symbol.for("id"); // Look up or create a symbol in the global registry
Symbol.iterator;  // A built-in, well-known symbol
```

#### Operations and conversions

We use `Symbol()` for a **new key**. The global symbol registry <sup>ES6</sup>
lets different parts of a program retrieve the **same symbol** by
name with `Symbol.for()`. Use `Symbol.keyFor()` to read that name.

| Operation | Expression | Result |
|---|---|---|
| Check the type | `typeof catalogId` | `"symbol"` |
| Reuse a description | `Symbol("id") === Symbol("id")` | `false` |
| Reuse a registry key | `Symbol.for("id") === Symbol.for("id")` | `true` |
| Read a registry key | `Symbol.keyFor(Symbol.for("id"))` | `"id"` |
| Check an unregistered symbol | `Symbol.keyFor(catalogId)` | `undefined` |
| Check a well-known symbol | `Symbol.keyFor(Symbol.iterator)` | `undefined` |
| Convert to a string | `String(catalogId)` | `"Symbol(id)"` |
| Convert to a boolean | `Boolean(catalogId)` | `true` |

**How does JavaScript know which method to call?** Some operations
look for a property with a specific built-in key. These keys are
called *well-known symbols*. For instance, `for...of` calls the method
at `Symbol.iterator` to get an iterator.

```javascript
const letters = "café"[Symbol.iterator]();

letters.next().value; // "c"
letters.next().value; // "a"
```

The ES6 specification writes `@@iterator` for `Symbol.iterator`.
Its description is `"Symbol.iterator"`. All 11 well-known symbols
listed below are shared across *realms* (environments with their own
global objects). They have no entry in the global symbol registry.

| JavaScript key | Used by | What it controls |
|---|---|---|
| `Symbol.hasInstance` | `instanceof` | Which values count as instances. |
| `Symbol.isConcatSpreadable` | `Array.prototype.concat()` | Whether to append an object as one item or spread its elements. |
| `Symbol.iterator` | `for...of` | How to obtain the default iterator. |
| `Symbol.match` | `match()` | How to find matches in a string. |
| `Symbol.replace` | `replace()` | How to replace matches. |
| `Symbol.search` | `search()` | How to find the index of a match. |
| `Symbol.species` | Methods such as `Array.prototype.map()` | Which constructor creates the result. |
| `Symbol.split` | `split()` | How to split a string into parts. |
| `Symbol.toPrimitive` | Conversion to a primitive | Which primitive value an object supplies. |
| `Symbol.toStringTag` | `Object.prototype.toString()` | The name in a result such as `"[object Book]"`. |
| `Symbol.unscopables` | `with` | Which property names are excluded from the scope. |

#### Pitfalls

**Can we retrieve a property by repeating the description?** We need
the original symbol. Each new call to `Symbol("id")` gives us a
different key.

```javascript
book[Symbol("id")];     // undefined
book[Symbol.for("id")]; // undefined
book[catalogId];        // "B-17"
```

**Is the catalog number private?** No. Both `Object.keys()` and
`JSON.stringify()` skip symbol keys, but we can still find them with
`Object.getOwnPropertySymbols()` <sup>ES6</sup>.

```javascript
const keys = Object.getOwnPropertySymbols(book);

Object.keys(book);     // ["id"]
JSON.stringify(book);  // '{"id":42}'
keys[0] === catalogId; // true
```

**When do we get a `TypeError`?** We cannot call `Symbol` with `new`
or convert a symbol to a number. To include a symbol in a message,
we first convert it to text with `String()`.

| Expression | Result |
|---|---|
| `new Symbol("id")` | `TypeError` |
| `"Key: " + catalogId` | `TypeError` |
| `"Key: " + String(catalogId)` | `"Key: Symbol(id)"` |
| `Number(catalogId)` | `TypeError` |
| `catalogId < Symbol("id")` | `TypeError` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### The `object` type

An *object* is a **collection of properties**. Each property has a
*key* that we use to read or write a value.

#### Values and limits

A property key can be **any string** (even `""`) or **any symbol** <sup>ES6</sup>.
A string key is also called a *property name*. Properties defined
directly on an object are its *own properties*. Each has a distinct key.

Some string keys also serve as indices. An *integer index* uses the
usual decimal spelling of a nonnegative integer. For instance, `"1"`
is an index, while `"01"` and `"-0"` are ordinary property names.

| Kind of key | Range of index values, inclusive |
|---|---|
| Integer index <sup>ES6</sup> | 0 to 9,007,199,254,740,991 ($2^{53} - 1$) |
| Array index | 0 to 4,294,967,294 ($2^{32} - 2$) |

Every array index is an integer index. The key `"4294967295"` is an
integer index just beyond the range of array indices.

#### Literals

An **object literal** encloses properties in braces. Suppose we want
to keep time in seconds and also read or set it in minutes.

```javascript
const timer = {
  seconds: 90,

  get minutes() {
    return this.seconds / 60;
  },

  set minutes(value) {
    this.seconds = value * 60;
  }
};

timer.minutes;     // 1.5
timer.minutes = 2;
timer.seconds;     // 120
```

- A **data property** stores a value. Here, `seconds` initially holds `90`.
- An **accessor property** uses a *getter*, a *setter* or both.
  Reading `minutes` calls the getter. Assigning `2` to `minutes` calls
  the setter, which stores `120` in `seconds`.

#### Operations and conversions

After setting the timer to two minutes, we can use either a dot or
brackets to read its properties. Brackets also let us use a variable
or a symbol as the key.

| Operation | Expression | Result |
|---|---|---|
| Read a data property | `timer.seconds` | `120` |
| Read by name | `timer["seconds"]` | `120` |
| Call the getter | `timer.minutes` | `2` |
| Check for a property | `"minutes" in timer` | `true` |
| List enumerable own string keys | `Object.keys(timer)` | `["seconds", "minutes"]` |
| Convert to a string | `String(timer)` | `"[object Object]"` |
| Convert to a boolean | `Boolean(timer)` | `true` |

Each property also has **attributes** that control what we can do
with it. For example, `Object.getOwnPropertyDescriptor(timer, "seconds")`
shows that all three attributes below are `true` for `seconds`.

| Attribute | What does `true` allow? |
|---|---|
| `writable` | Assign a new value to a data property. |
| `enumerable` | Include an own string key in `Object.keys()`. |
| `configurable` | Delete the property or change how it is defined. |

For an accessor property, the setter determines how a write is handled.

#### Pitfalls

**Does assigning an object make a copy?** Both variables below refer
to the **same object**. A second literal creates a different object,
even if all the properties have the same values.

```javascript
const first = { seconds: 90 };
const second = first;

second.seconds = 120;
first.seconds;               // 120
first === second;            // true
first === { seconds: 120 };  // false
```

**Where did this property come from?** If an object has no own property
with the key we read, JavaScript looks for it on the object's *prototype*,
then on the next prototype, and so on. A property found this way is
**inherited**. Here, `Object.create(timer)` makes `timer` the prototype
of `alarm`. To see when `seconds` becomes an own property, check
`Object.hasOwn()` <sup>ES2022</sup> before and after the assignment.

```javascript
const alarm = Object.create(timer);

alarm.minutes;                   // 2
"seconds" in alarm;              // true
Object.hasOwn(alarm, "seconds"); // false

alarm.minutes = 3;
Object.hasOwn(alarm, "seconds"); // true
alarm.seconds;                   // 180
timer.seconds;                   // 120
```

The inherited setter runs with `alarm` as `this`. Writing to `this.seconds`
creates an own property on `alarm`. The original `timer` keeps its value.

**Why does writing to an array change its length?** An *ordinary
object* follows the default rules for properties. An *exotic object*
has special rules for some operations. Arrays are exotic objects.
Writing to an array index greater than or equal to the current
`length` increases `length` to that index plus one.

```javascript
const times = [];
times["01"] = 90; // An ordinary property name
times.length;     // 0

times[1] = 120;   // An array index
times["1"];       // 120
times.length;     // 2
```

JavaScript converts the numeric key `1` to the string `"1"`. Both
expressions access the same property. The key `"01"` is distinct.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Expressions and operators](./3-expressions.md) →
