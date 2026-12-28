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

| Property | Value |
|---|:---:|
| Maximum finite value | $2^{1024} - 2^{971}$ ($\approx 1.80 \times 10^{308}$) |
| Minimum positive value | $1 / 2^{1074}$ ($\approx 4.94 \times 10^{-324}$) |
| Minimum positive normal | $1 / 2^{1022}$ ($\approx 2.23 \times 10^{-308}$) |
| Safe integer range | −9,007,199,254,740,991 to 9,007,199,254,740,991 ($-2^{53} + 1$ to $2^{53} - 1$) |
| Precision | 53 significant bits for normal numbers |
| Special values | `+0`, `-0`, `Infinity`, `-Infinity`, `NaN` |

There are $2^{64} - 2^{53}$ **finite values**, half with each sign. For
every positive finite number there is a negative one of the same
magnitude. Zero itself has two representations, `+0` and `-0`.

- `+0` is **positive zero**. We get it when we write `0`.
- `-0` is **negative zero**. Multiplying `0` by `-1` gives us `-0`.
  Both zeros compare equal, so `+0 === -0` is `true`.
- `Infinity` is **positive infinity**. It is greater than every finite
  number. For instance, `1 / 0` gives us `Infinity`.
- `-Infinity` is **negative infinity**. It is less than every finite
  number. For instance, `-1 / 0` gives us `-Infinity`.
- `NaN` stands for **Not-a-Number**. We get it when an operation has
  no defined numeric result, as in `0 / 0`.

Why does the safe integer range stop at $2^{53} - 1$?

- We can represent an integer **exactly** when no rounding is needed.
  This holds for every integer from $-2^{53}$ to $2^{53}$, including
  both ends.
- An integer is **safe** if we can represent it exactly and no other
  integer rounds to it.

Suppose we start at 9,007,199,254,740,991 and count one step at a time.

1. Adding one gives us 9,007,199,254,740,992 ($2^{53}$) exactly.
2. Adding one again should give us 9,007,199,254,740,993, but JavaScript
   rounds it back to 9,007,199,254,740,992.

Both integers give us the same `number` value. This is why the last
**safe** integer is one step below $2^{53}$.

##### Literals and construction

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

Some operations first convert a `number` to a **fixed-width integer**.

- Bitwise operations on `number` values use 32-bit integers. For
  instance, bitwise OR (`|`) converts both operands to signed integers
  from $-2^{31}$ through $2^{31} - 1$.
- Assigning a `number` to an element of a `Uint16Array` converts it to
  an unsigned 16-bit integer, from $0$ through $2^{16} - 1$.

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

##### Representation

Of the 64 bits in binary64, one encodes the *sign*, 11 encode the
*exponent* and 52 encode the *fraction*. The exponent bias is 1023.

- When all 11 exponent bits are set to 1 and the fraction is zero,
  the sign bit determines whether the value is `Infinity` or `-Infinity`.
- A `NaN` encoding has all 11 exponent bits set to 1 and a nonzero
  fraction. The sign bit can be either 0 or 1. In ECMAScript, all
  $2(2^{52} - 1) = 2^{53} - 2$ encodings represent **a single value**.

Whether external code can distinguish these `NaN` encodings depends on
the implementation. The bits we read from an `ArrayBuffer` may differ
from those the JavaScript engine uses internally for the same value.

The two infinities and the encodings of `NaN` account for $2^{53}$
bit patterns. Excluding both zeros as well leaves $2^{64} - 2^{53} - 2$
**finite nonzero values**. We can express each one in the form

$$
s \cdot m \cdot 2^e
$$

where $s$ is either $+1$ or $-1$, $m$ is a positive integer called the
*significand* and $e$ is an integer called the *exponent*.

| Kind | Significand | Exponent | Number of values |
|---|---|---|---|
| Normal | $2^{52} \leq m < 2^{53}$ | $-1074 \leq e \leq 971$ | $2^{64} - 2^{54}$ |
| Subnormal | $1 \leq m < 2^{52}$ | $e = -1074$ | $2^{53} - 2$ |

For **normal numbers**, the leading $1$ of $m$ is implicit. The 52
bits of the fraction therefore give us **53 bits of precision**.

If $E$ is the unsigned integer in the exponent field of a normal
number, subtracting the bias gives us $E - 1023$. Writing the
significand as an integer moves the binary point 52 places to the
right, so $e = E - 1023 - 52$.

The smallest positive normal number is $2^{52} \cdot 2^{-1074} = 2^{-1022}$.
For **subnormal numbers**, we keep $e = -1074$ and allow smaller
values of $m$. When $m = 1$ and $s = +1$, we get $2^{-1074}$.

To round an exact nonzero real number $x$, we start with the finite
values and count zero only once. To account for **overflow**, we also
consider two hypothetical values, $\pm 2^{1024} = \pm 2^{53} \cdot 2^{971}$.

We choose the value **nearest** to $x$. If two values are equally
close, we choose the one with an **even significand**. This rule is
called *round to nearest, ties to even*.

The last bit of $m$ tells us whether the significand is even ($0$)
or odd ($1$). For this purpose, both zeros and the two hypothetical
values have even significands.

- If we choose zero, it takes the sign of $x$. For instance,
  $-2^{-1075}$ rounds to `-0`.
- If we choose $2^{1024}$ or $-2^{1024}$, the result is `Infinity`
  or `-Infinity`, respectively.

Why does adding $1$ to $2^{53}$ give us $2^{53}$ again? The exact
sum lies halfway between two consecutive representable numbers.

$$
\begin{aligned}
2^{53} &= 2^{52} \cdot 2^1 \cr
2^{53} + 2 &= (2^{52} + 1) \cdot 2^1
\end{aligned}
$$

Only the first significand is even, so $2^{53} + 1$ rounds to $2^{53}$.
This makes $2^{53} - 1$ the **largest safe integer**.
