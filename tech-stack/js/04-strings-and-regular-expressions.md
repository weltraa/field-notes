<a id='top'></a>

## Strings and regular expressions

A *string* is an immutable sequence of UTF-16 code units. JavaScript
uses strings even for a single character. A *regular expression*
describes a pattern to find in text.

### String literals

Single and double quotes create ordinary string literals. Backticks
create a **template literal** <sup>ES6</sup> that can span lines and
insert the value of an expression with `${...}`.

```js
'hello' === "hello";         // true
`2 + 3 = ${2 + 3}`;          // "2 + 3 = 5"
"one\ntwo".split("\n");      // ["one", "two"]
"\u00E9";                    // "é"
"\u{1F600}";                 // "😀"
"\uD83D\uDE00" === "😀";     // true
```

`\uXXXX` specifies a single code unit. The braced form `\u{...}`
<sup>ES6</sup> specifies a Unicode code point.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### String methods

String methods can return new text without modifying the original.
JavaScript looks up methods like `toUpperCase` on `String.prototype`
as if it had temporarily wrapped the primitive in an object. This is
called **boxing**.

| Expression | Result |
|---|---|
| `"  blue  ".trim()` | `"blue"` |
| `"blue".toUpperCase()` | `"BLUE"` |
| `"blue".includes("lu")` | `true` |
| `"blue".indexOf("z")` | `-1` |
| `"blue".slice(1, 3)` | `"lu"` |
| `"blue".slice(-2)` | `"ue"` |
| `"red,blue".split(",")` | `["red", "blue"]` |
| `"a-b-c".replace("-", "/")` | `"a/b-c"` |
| `"a-b-c".replaceAll("-", "/")` | `"a/b/c"` |

`slice(start, end)` excludes the end index. A negative index counts
backward from the end. With a string pattern, `replace()` changes
the first match and `replaceAll()` <sup>ES2021</sup> changes every match.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Unicode and length

`length` counts 16-bit **code units**. Indexing starts at zero and
reads one unit at a time. A Unicode **code point** can occupy one
unit or a pair. A single visible character can combine several code
points. The string iterator used by `for...of` and spread (`...`)
<sup>ES6</sup> reads one code point at a time.

| String `s` | Units (`s.length`) | Points (`[...s].length`) | Display |
|---|---|---|---|
| `"é"` | 1 | 1 | é |
| `"e\u0301"` | 2 | 2 | é |
| `"😀"` | 2 | 1 | 😀 |

A **surrogate pair** consists of a high surrogate (`0xD800`–`0xDBFF`)
followed by a low surrogate (`0xDC00`–`0xDFFF`). `charCodeAt()` reads
one code unit. Each half of the pair contributes ten bits to the
offset from `0x10000`. Starting at the high surrogate, `codePointAt()`
<sup>ES6</sup> combines both halves for us.

```js
const high = "😀".charCodeAt(0); // 0xD83D
const low = "😀".charCodeAt(1);  // 0xDE00

0x10000 + (high - 0xD800) * 0x400 + (low - 0xDC00); // 0x1F600
"😀".codePointAt(0);    // 0x1F600
"\uD83D".codePointAt(0); // 0xD83D
"a\0b".length;          // 3
```

Strings can contain unpaired surrogates and embedded zero code units.
ECMAScript allows up to 2⁵³ − 1 code units per string. An engine may
impose a lower limit.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparing strings

For two strings, `===` compares the exact sequence of code units.
The `<` operator compares them in order, starting at the left.

```js
"10" < "2";                   // true
Number("10") < Number("2");   // false
"2" + 3;                      // "23"
Number("2") + 3;              // 5
"é" === "e\u0301";            // false
"é" === "e\u0301".normalize(); // true
```

`normalize()` <sup>ES6</sup> uses Unicode Normalization Form C (NFC)
by default. Here it combines the letter and accent into `"é"`.
For language-sensitive ordering, use `a.localeCompare(b)`. A negative
result places `a` first, a positive result places `b` first and zero
means the strings compare as equal under the chosen rules.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Regular expressions

Write a pattern between slashes and place flags after the closing
slash. Use `test()` for a yes-or-no answer, `match()` to extract text
and `replace()` to substitute it.

```js
const code = /^[A-Z]{2}\d{3}$/i;

code.test("ab123");                // true
code.test("ab1234");               // false
"x=12 y=3".match(/\d+/g);         // ["12", "3"]
"abc".match(/\d+/);               // null
"Blue blue".replace(/blue/gi, "x"); // "x x"
```

| Part | Meaning |
|---|---|
| `^` and `$` | Start and end of input by default |
| `[A-Z]{2}` | Exactly two letters in the range `A` to `Z` |
| `\d{3}` | Exactly three ASCII digits |
| `\d+` | One or more ASCII digits |
| `i` | Ignore case |
| `g` | Find successive matches |

With `g` or `y` (sticky), `test()` uses and updates the expression's
`lastIndex`. Omit both flags for independent tests or reset `lastIndex`
to zero before each test.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [03. Numbers and BigInt](./03-numbers-and-bigint.md) ·
[Contents](./README.md#contents) ·
[05. Variables](./05-variables.md) →
