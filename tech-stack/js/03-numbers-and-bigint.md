<a id='top'></a>

## Numbers and BigInt

JavaScript has two numeric types. `number` represents integers and
fractions using binary floating point. `bigint` <sup>ES2020</sup>
represents exact integers with no fixed bit width.

### Numeric literals

An ordinary numeric literal has type `number`. Append `n` to an
integer literal to create a `bigint`. Binary and octal prefixes
<sup>ES6</sup> select the base. Numeric separators <sup>ES2021</sup>
make long digit sequences easier to read.

| Form | Literal | Value in decimal |
|---|---|---|
| Decimal | `42`, `4.2e1` | `42` |
| Binary | `0b101010` | `42` |
| Octal | `0o52` | `42` |
| Hexadecimal | `0x2a` | `42` |
| With separators | `1_000_000` | `1000000` |
| BigInt | `0x2an` | `42n` |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Precision and limits

A `number` uses the IEEE 754 **binary64** format. Normal values have
53 significant binary digits. Within the **safe integer** range,
every integer is exact and distinct from its neighbors.

| Constant | Meaning | Value |
|---|---|---|
| `Number.MIN_SAFE_INTEGER` | Smallest safe integer | `-9007199254740991` |
| `Number.MAX_SAFE_INTEGER` | Largest safe integer | `9007199254740991` |
| `Number.MAX_VALUE` | Largest finite number | ≈ 1.80 × 10³⁰⁸ |
| `Number.MIN_VALUE` | Smallest positive number | Typically 2⁻¹⁰⁷⁴ |
| `Number.EPSILON` | Gap from 1 to the next larger number | 2⁻⁵² |

The most negative finite value is `-Number.MAX_VALUE`. Outside the
safe range, consecutive integers can round to the same number.

```js
const limit = 2 ** 53;

Number.isInteger(limit);     // true
Number.isSafeInteger(limit); // false
limit === limit + 1;         // true
0.1 + 0.2;                   // 0.30000000000000004
```

Many decimal fractions also need rounding in binary. Compare
measurements with a tolerance suited to their magnitude and precision.
The gap between adjacent numbers grows as their magnitude increases.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Special values

Positive and negative zero compare equal with `===`. Their signs
affect division. Overflow can also produce either infinity.
The constants `Number.POSITIVE_INFINITY`, `Number.NEGATIVE_INFINITY`
and `Number.NaN` hold `Infinity`, `-Infinity` and `NaN`, respectively.

```js
0 === -0;              // true
Object.is(0, -0);      // false
1 / 0;                 // Infinity
1 / -0;                // -Infinity
Number.MAX_VALUE * 2;  // Infinity
0 / 0;                 // NaN
NaN === NaN;           // false
Number.isNaN(NaN);     // true
```

`NaN` is a `number` value for an invalid numeric result.
`Number.isNaN()` and `Number.isFinite()` <sup>ES6</sup> test a value
without converting it. Both return `false` for the string `"42"`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Converting and formatting numbers

`Number()` converts a whole string, ignoring surrounding whitespace.
An empty or whitespace-only string becomes `0`. `parseInt()` reads an
integer in the specified base. `parseFloat()` reads a decimal number.
Both accept a numeric prefix followed by other text.

| Expression | Result |
|---|---|
| `Number(" 12.5 ")` | `12.5` |
| `Number("12px")` | `NaN` |
| `Number(undefined)` | `NaN` |
| `parseInt("12px", 10)` | `12` |
| `parseInt("ff", 16)` | `255` |
| `parseFloat("12.5px")` | `12.5` |

Format after calculating. Each method below returns a string.

| Expression | Format | Result |
|---|---|---|
| `(2.5).toFixed(2)` | Two decimal places | `"2.50"` |
| `(12.34).toPrecision(3)` | Three significant digits | `"12.3"` |
| `(255).toString(16)` | Base 16 | `"ff"` |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### BigInt

For integers beyond the safe range, use a BigInt literal or pass the
digits as a string to `BigInt()`. A `number` may have already lost
precision before conversion.

```js
const n = 9007199254740993n;

BigInt("9007199254740993") === n; // true
BigInt(9007199254740993) === n;   // false
Number(n);                        // 9007199254740992
String(n);                        // "9007199254740993"
n + 1n;                           // 9007199254740994n
-7n / 2n;                         // -3n
1n === 1;                         // false
```

BigInt division truncates toward zero. Division by `0n` throws a
`RangeError`. Arithmetic with mixed numeric types, such as `1n + 1`,
throws a `TypeError`. Convert both operands to the same numeric type
first. Engines and available memory limit integer size in practice.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [02. Data types](./02-data-types.md) ·
[Contents](./README.md#contents) ·
[04. Strings and regular expressions](./04-strings-and-regular-expressions.md) →
