<a id='top'></a>

## Standard built-ins

ECMAScript supplies built-in objects such as `JSON` and `Math` in
both browsers and Node.js. For methods specific to a value, see
[strings](./04-strings-and-regular-expressions.md),
[objects](./09-objects-and-prototypes.md#working-with-objects)
and [arrays](./10-arrays.md#operations).

### JSON

**JSON** represents data as text. It allows objects, arrays, strings,
numbers, `true`, `false` and `null`. Strings and property names require
double quotes. Comments and trailing commas are invalid.

```js
const point = JSON.parse('{"x":2,"y":5}');

point.x;                           // 2
JSON.stringify(point);             // '{"x":2,"y":5}'
JSON.stringify({ x: undefined });  // '{}'
JSON.stringify([undefined]);       // '[null]'
```

- `JSON.parse` throws a [`SyntaxError`](./14-errors.md#recognizing-an-error)
  for malformed input. Check the shape of the resulting value separately.
- `JSON.stringify` omits object properties whose values are `undefined`,
  functions or symbols. In arrays those entries become `null`.
  `NaN` and infinities also become `null`.
- Circular references and BigInt values cause a `TypeError` by default.
  To preserve a large integer, send its decimal digits as a string
  and convert it back with [`BigInt`](./03-numbers-and-bigint.md#bigint).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Rounding and bounds

The methods on `Math` operate on numbers. Negative inputs make the
differences between rounding rules easier to see.

| Expression | Result | Rule |
|---|---|---|
| `Math.floor(-2.7)` | `-3` | Round down. |
| `Math.ceil(-2.7)` | `-2` | Round up. |
| `Math.trunc(-2.7)` <sup>ES6</sup> | `-2` | Drop the fractional part. |
| `Math.round(-2.5)` | `-2` | Round to nearest, ties toward +∞. |
| `Math.abs(-7)` | `7` | Distance from zero. |
| `Math.min(3, 7)` | `3` | Smallest argument. |
| `Math.max(3, 7)` | `7` | Largest argument. |

To keep a value between `0` and `100`, combine the two bounds.

```js
const clamp = x => Math.min(100, Math.max(0, x));

clamp(-1);  // 0
clamp(42);  // 42
clamp(120); // 100
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Dates and times

A valid `Date` represents an instant as milliseconds relative to
midnight UTC on January 1, 1970. `Date.now()` returns the current
timestamp. A trailing `Z` in an ISO date-time string specifies UTC.

```js
const start = new Date("2025-01-01T23:30:00Z");
const end = new Date("2025-01-02T00:00:00Z");

(end - start) / 60000; // 30 minutes
start.toISOString();   // "2025-01-01T23:30:00.000Z"
start.getUTCMonth();   // 0
start.getUTCDate();    // 1
```

`getMonth()` and `getUTCMonth()` count January as `0`. The first uses
the host's local time zone. Use the UTC methods for consistent results
across time zones. `Number.isNaN(date.getTime())` detects an invalid date.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [16. Modules](./16-modules.md) ·
[Contents](./README.md#contents) ·
[18. Input and output in Node.js](./18-input-and-output-in-nodejs.md) →
