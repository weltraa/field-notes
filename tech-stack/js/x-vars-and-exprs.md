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

The `number` type represents the **double-precision 64-bit** format 
(IEEE 754-2008)

##### Values and limits

| Property               | Value                 |
|------------------------|-----------------------|
| Maximum finite value   | ±1.7976931348623e+308 |
| Minimum positive value | 5e-324                |
| Minimum positive normal| 2^-1022               |
| Safe integer range     | ±(2^53 - 1)           |
| Precision              | 53 significant bits   |
| Special values         | +0, -0, ±Infinity, NaN|

##### Literals and construction

```javascript
42          // Decimal
3.14        // Fractional
1e3         // Scientific notation
0b1010      // Binary
0o12        // Octal
0xFF        // Hexadecimal
1_000_000   // Numeric separator
```

In the global scope, the **identifier** `NaN` denotes the special
numeric value *Not-a-Number*.

##### Operations and conversions

- Arithmetic: `+`, `-`, `*`, `/`, `%`, `**`.
- Comparison: `===`, `!==`, `<`, `>`, `<=`, `>=`.
- Conversion: `Number()`, `parseInt()`, `parseFloat()`.
- Validation: `Number.isNaN()`, `Number.isFinite()`,
  `Number.isInteger()`, `Number.isSafeInteger()`.
- Formatting: `toFixed()`, `toPrecision()`, `toString()`.
- Bitwise operations use fixed-width 32-bit integers.

##### Pitfalls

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

##### Representation

IEEE 754 binary64:

- Sign: 1 bit.
- Exponent: 11 bits.
- Fraction: 52 bits.
- Exponent bias: 1023.
- Normal numbers have an implicit leading 1.
- Subnormal numbers allow representation closer to zero.
- Rounding: round to nearest, ties to even.
- Overflow may produce infinity.
- Tiny nonzero results may round to signed zero.
- A `NaN` encoding has all 11 exponent bits set to 1 and a nonzero
  fraction. The sign bit can be either 0 or 1. In ECMAScript, all
  $2(2^{52} - 1) = 2^{53} - 2$ encodings represent **a single value**.

Internal storage is implementation-dependent.

##### Pending

In some implementations, external code might be able to detect a difference between various Not-a-Number values, but such behaviour is implementation-dependent; to ECMAScript code, all NaN values are indistinguishable from each other.

 The bit pattern that might be observed in an ArrayBuffer (see 24.1) after a Number value has been stored into it is not necessarily the same as the internal representation of that Number value used by the ECMAScript implementation.


 There are two other special values, called positive Infinity and negative Infinity. For brevity, these values are also referred to for expository purposes by the symbols +∞ and −∞, respectively. (Note that these two infinite Number values are produced by the program expressions +Infinity (or simply Infinity) and -Infinity.)

The other 18437736874454810624 (that is, 264−253) values are called the finite numbers. Half of these are positive numbers and half are negative numbers; for every finite positive Number value there is a corresponding negative value having the same magnitude.

Note that there is both a positive zero and a negative zero. For brevity, these values are also referred to for expository purposes by the symbols +0 and −0, respectively. (Note that these two different zero Number values are produced by the program expressions +0 (or simply 0) and -0.)

The 18437736874454810622 (that is, 264−253−2) finite nonzero values are of two kinds:

18428729675200069632 (that is, 264−254) of them are normalized, having the form
s × m × 2e

where s is +1 or −1, m is a positive integer less than 253 but not less than 252, and e is an integer ranging from −1074 to 971, inclusive.

The remaining 9007199254740990 (that is, 253−2) values are denormalized, having the form
s × m × 2e

where s is +1 or −1, m is a positive integer less than 252, and e is −1074.

Note that all the positive and negative integers whose magnitude is no greater than 253 are representable in the Number type (indeed, the integer 0 has two representations, +0 and -0).

A finite number has an odd significand if it is nonzero and the integer m used to express it (in one of the two forms shown above) is odd. Otherwise, it has an even significand.

In this specification, the phrase “the Number value for x” where x represents an exact nonzero real mathematical quantity (which might even be an irrational number such as π) means a Number value chosen in the following manner. Consider the set of all finite values of the Number type, with −0 removed and with two additional values added to it that are not representable in the Number type, namely 21024 (which is +1 × 253 × 2971) and −21024 (which is −1 × 253 × 2971). Choose the member of this set that is closest in value to x. If two values of the set are equally close, then the one with an even significand is chosen; for this purpose, the two extra values 21024 and −21024 are considered to have even significands. Finally, if 21024 was chosen, replace it with +∞; if −21024 was chosen, replace it with −∞; if +0 was chosen, replace it with −0 if and only if x is less than zero; any other chosen value is used unchanged. The result is the Number value for x. (This procedure corresponds exactly to the behaviour of the IEEE 754-2008 “round to nearest, ties to even” mode.)

Some ECMAScript operators deal only with integers in specific ranges such as −231 through 231−1, inclusive, or in the range 0 through 216−1, inclusive. These operators accept any value of the Number type but first convert each such value to an integer value in the expected range. See the descriptions of the numeric conversion operations in 7.1.


Zero has two representations, `+0` and `-0`. Although they compare equal,
`1 / +0` gives **positive infinity** (`Infinity`), while `1 / -0` gives
**negative infinity** (`-Infinity`).

Dividing zero by zero gives `NaN` (*Not-a-Number*), which is itself a
value of the `number` type.