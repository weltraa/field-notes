<!--
  TODOs:
    - Internal represeentation of `undefined` and `boolean`
-->

## Variables and expressions

### Primitive data types

> `undefined`, `null`, `boolean`, `number`, `string`, `symbol`, `object`

---

#### The `undefined` and `null` type

Although both values represent forms of absence, there is an important 
**semantic distinction** between them. The distinction is between 
**not knowing whether something exists** (`undefined`) and 
**knowing that something does not exist** (`null`).

Any variable that has not been asigned a value has the value `undefined`.

#### The `boolean` type

Represents a **logical entity** having two values, called `true` and `false`.

#### The `number` type

The `number` type uses the **64-bit double-precision binary floating-point
format** (binary64) defined in IEEE 754-2008.

##### Values and limits

| Property | Value | JavaScript constant |
|---|:---:|---|
| Maximum finite value | $2^{1024} - 2^{971}$ ($\approx 1.80 \times 10^{308}$) | `Number.MAX_VALUE` |
| Minimum positive value | $1 / 2^{1074}$ ($\approx 4.94 \times 10^{-324}$) | `Number.MIN_VALUE` |
| Minimum positive normal | $1 / 2^{1022}$ ($\approx 2.23 \times 10^{-308}$) | — |
| Smallest safe integer | −9,007,199,254,740,991 ($-2^{53} + 1$) | `Number.MIN_SAFE_INTEGER` |
| Largest safe integer | 9,007,199,254,740,991 ($2^{53} - 1$) | `Number.MAX_SAFE_INTEGER` |
| Precision of normal numbers | 53 significant bits | — |
| Gap from 1 to the next larger number | $1 / 2^{52}$ ($\approx 2.22 \times 10^{-16}$) | `Number.EPSILON` |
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

##### Literals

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

##### Operations and conversions

- Arithmetic: `+`, `-`, `*`, `/`, `%`, `**`.
- Comparison: `===`, `!==`, `<`, `>`, `<=`, `>=`.
- Conversion: `Number()`, `parseInt()`, `parseFloat()`.
- Validation: `Number.isNaN()`, `Number.isFinite()`,
  `Number.isInteger()`, `Number.isSafeInteger()`.
- Formatting: `toFixed()`, `toPrecision()`, `toString()`.

##### Pitfalls

Although `+0` and `-0` compare equal, `1 / +0` gives `Infinity` while
`1 / -0` gives `-Infinity`. Dividing zero by zero gives `NaN`, which
is itself a value of the `number` type.

```javascript
0.1 + 0.2           // 0.30000000000000004
NaN === NaN         // false
0 / 0               // NaN
1 / 0               // Infinity
1 / -0              // -Infinity
Number("")          // 0
Number(undefined)   // NaN
2 ** 53 === 2 ** 53 + 1 // true
```

- Use `BigInt` for exact integers beyond the safe range.
- Use `Number.isNaN()` to detect NaN.
- Use `Math.trunc()` instead of `x | 0` for truncation.
- Avoid exact equality for approximate floating-point
  calculations when rounding errors are relevant.
