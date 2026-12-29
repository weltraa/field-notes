<a id="readme-top"></a>

## Common built-ins

### Working with objects

Use `Object.keys()` to list an object's own enumerable string keys.
Use `Object.values()` and `Object.entries()` <sup>ES2017</sup> for the corresponding
values and key-value pairs.

```javascript
const stock = { tea: 4, coffee: 2 };

Object.keys(stock);    // ["tea", "coffee"]
Object.values(stock);  // [4, 2]
Object.entries(stock); // [["tea", 4], ["coffee", 2]]

const updated = { ...stock, tea: 3 };
updated.tea; // 3
stock.tea;   // 4
```

Object spread <sup>ES2018</sup> copies the values of enumerable own properties.
Their keys can be strings or symbols <sup>ES6</sup>. Later properties replace
earlier ones with the same key. The copy is **shallow**. Nested
objects are still shared.

To go from pairs back to an object, use `Object.fromEntries(pairs)` <sup>ES2019</sup>.
This also works with a [map](./7-collections.md#maps-and-sets) whose
keys are strings or symbols.

<details>
<summary><strong>Under the hood</strong> · What happens to a getter when we spread an object?</summary>

For each key it copies, spread reads the value and creates a data
property on the new object. If the property has a
[getter](./2-data-types.md#the-object-type), that read runs it once.

```javascript
const pair = {
  price: 5,
  get total() { return 2 * this.price; }
};

const sale = { ...pair, price: 4 };
sale.price; // 4
sale.total; // 10
```

The getter runs on `pair` while its price is `5`. The later `price: 4`
changes the price in `sale`, whose `total` already holds the number `10`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### JSON

**JSON** is a text format for exchanging data. A JSON value can be
an object, an array, a string, a number, `true`, `false` or `null`.
Property names and strings use double quotes.

```javascript
const text = '{"item":"tea","quantity":2}';
const order = JSON.parse(text);

order.quantity;                   // 2
JSON.stringify(order);            // '{"item":"tea","quantity":2}'
JSON.stringify([undefined]);      // '[null]'
JSON.stringify({ x: undefined }); // '{}'
```

- `JSON.parse()` throws a [`SyntaxError`](./9-errors.md#pitfalls) for
  malformed input, including a trailing comma.
- `JSON.stringify()` throws a `TypeError` for circular references or
  `bigint` <sup>ES2020</sup> values by default. To preserve a large integer exactly,
  send it as a decimal string and read it back with `BigInt()`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Text and regular expressions

For a fixed piece of text, use string methods directly. For a
*pattern*, write a regular expression between slashes.

```javascript
const line = "  tea, coffee  ".trim();

line.split(", ");               // ["tea", "coffee"]
line.replace("tea", "milk");    // "milk, coffee"
"Tea tea".replace(/tea/gi, "x"); // "x x"
"box 12, bag 3".match(/\d+/g);  // ["12", "3"]
```

**Does a code have two letters followed by three digits?**

```javascript
const code = /^[A-Z]{2}\d{3}$/i;

code.test("ab123");  // true
code.test("ab1234"); // false
```

| Part | Meaning |
|---|---|
| `^` and `$` | Start and end of the input |
| `[A-Z]{2}` | Exactly two letters in the range `A` to `Z` |
| `\d{3}` | Exactly three digits from `0` to `9` |
| `\d+` | One or more digits |
| `i` | Ignore case |
| `g` | Search globally for successive matches |

For independent yes-or-no tests, leave off `g`. With it, `test()`
remembers the next starting position in `lastIndex`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Rounding and bounds

| What do we need? | Expression | Result |
|---|---|---|
| Round down | `Math.floor(-2.7)` | `-3` |
| Round up | `Math.ceil(-2.7)` | `-2` |
| Drop the fraction | `Math.trunc(-2.7)` <sup>ES6</sup> | `-2` |
| Nearest integer, ties toward positive infinity | `Math.round(-2.5)` | `-2` |
| Distance from zero | `Math.abs(-7)` | `7` |
| Smallest and largest | `Math.min(3, 7)`, `Math.max(3, 7)` | `3`, `7` |
| Keep `x` between `0` and `100` | `Math.min(100, Math.max(0, x))` | `100` for `x = 120` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Dates and times

A valid `Date` represents an instant as milliseconds from midnight
on January 1, 1970 in UTC. `Date.now()` gives us the current timestamp.
A trailing `Z` in a date string specifies UTC.

```javascript
const start = new Date("2025-01-01T23:30:00Z");
const end = new Date("2025-01-02T00:00:00Z");

(end - start) / 60000; // 30 minutes
start.toISOString();   // "2025-01-01T23:30:00.000Z"
start.getUTCMonth();   // 0
start.getUTCDate();    // 1
```

`getMonth()` and `getUTCMonth()` count January as `0`. Use the `UTC`
methods when the result should be independent of the computer's
local time zone. Use `Number.isNaN(date.getTime())` <sup>ES6</sup> to detect an
invalid date.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Input and output](./12-input-and-output.md) · [Contents](./README.md#contents)
