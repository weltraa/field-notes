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

The $2^{64} - 2^{53}$ **finite values** come in pairs, like `7` and
`-7` or `+0` and `-0`. Both zeros compare equal.

Every integer from $-2^{53}$ to $2^{53}$ is **exactly representable**.
No rounding is needed. An integer is **safe** if it is exact and no
other integer rounds to it. Since $2^{53} + 1$ rounds back to $2^{53}$,
the largest safe integer is $2^{53} - 1$.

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

Why does `65537.9` become `65537` in one case and `1` in the other?
Both operations drop the fractional part. What happens next depends
on how many **bits** (binary digits) we have for the integer.

```javascript
const x = 65537.9;
const values = new Uint16Array(1); // One slot for a 16-bit integer

x | 0;          // 65537
values[0] = x;
values[0];      // 1
x;              // 65537.9
```

- In `x | 0`, the **bitwise OR** operator converts both numbers to
  **signed 32-bit integers**. *Signed* means we can use negative
  values too. The range is $-2^{31}$ to $2^{31} - 1$, so `65537` fits.
  OR with zero leaves every bit unchanged.
- Each slot in a `Uint16Array` holds an **unsigned 16-bit integer**.
  *Unsigned* means the range starts at zero. With 16 bits we have
  $2^{16} = 65{,}536$ possible values, from 0 to 65,535. After 65,535
  we start over at 0, so 65,536 becomes 0 and 65,537 becomes 1.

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

Each `number` has a binary64 representation with **1 sign bit**,
**11 exponent bits** and **52 fraction bits**.

| For a `number` called `x` | Quick check |
|---|---|
| Is it finite? Both zeros count. | `Number.isFinite(x)` |
| Is it `NaN`? | `Number.isNaN(x)` |
| Is it infinite? | `Math.abs(x) === Infinity` |
| Is it negative zero? | `Object.is(x, -0)` |
| Is it a safe integer? | `Number.isSafeInteger(x)` |
| Is it normal? | `Number.isFinite(x) && Math.abs(x) >= 2 ** -1022` |
| Is it subnormal? | `x !== 0 && Math.abs(x) < 2 ** -1022` |

###### How to read the 64 bits

Try `(6.5).toString(2)`. It gives us `"110.1"`, the binary form of
`6.5`. The three ones stand for 4, 2 and one half.

$$
6.5 = 4 + 2 + \frac{1}{2} = 110.1_2 = 1.101_2 \times 2^2
$$

The small $2$ after a number means its digits are binary. Moving the
point two places to the left gives us $1.101_2$. Multiplying by $2^2$
puts the point back where it was.

| Field | Bits | What it tells us | For `6.5` |
|---|---:|---|---|
| Sign | 1 | `0` for positive, `1` for negative | `0` |
| Exponent | 11 | How far to move the binary point | $1025 - 1023 = 2$ |
| Fraction | 52 | The digits after the binary point | `101` followed by 49 zeros |

The exponent field holds an unsigned integer $E$. For a **normal
number**, we subtract 1023, called the *bias*, to get the exponent.
This lets us use the same field for positive and negative exponents.

###### What the bit pattern means

Read the exponent field first. Its smallest and largest values, 0 and
2047, have special meanings. A zero fraction means all 52 bits are zero.

| Exponent field $E$ | Fraction | Value |
|---|---|---|
| 0 | Zero | `+0` or `-0` |
| 0 | Nonzero | Subnormal number |
| 1 to 2046 | Any | Normal number |
| 2047 | Zero | `Infinity` or `-Infinity` |
| 2047 | Nonzero | `NaN` |

When $E = 2047$, all 11 exponent bits are `1`. Either sign is possible,
so there are $2 \cdot 2^{52} = 2^{53}$ bit patterns in the last two
rows. Two encode the infinities. The other $2^{53} - 2$ all represent
**one value** in JavaScript, `NaN`.

Some implementations let external code distinguish these `NaN` encodings.
The bytes we read from an `ArrayBuffer` may differ from the way the
engine stores the same value internally.

###### Normal and subnormal numbers

For **normal numbers**, we place the binary point just after the first
`1`, as in $1.101_2 \times 2^2$. Since we know the leading `1` is there,
we only need to store the 52 digits after the point. This gives us
**53 bits of precision**.

The smallest positive normal number is $2^{-1022}$. **Subnormal
numbers** let us get closer to zero. We keep the exponent at $-1022$
and use a leading `0`. Each step toward zero is now $2^{-1074}$.

###### Exact ranges and counts

We can write any finite nonzero number in the form

$$
s \cdot m \cdot 2^e
$$

- $s$ is the **sign**, either $+1$ or $-1$.
- $m$ is the **significand**, the significant binary digits read as
  a positive integer.
- $e$ is the **exponent** that puts the binary point back in place.

Writing $m$ as an integer moves the point 52 places to the right.
To keep the same value, we subtract 52 from the exponent.

- For normal numbers, $e = E - 1023 - 52$. For `6.5`, we get
  $e = 2 - 52 = -50$.
- For subnormal numbers, $e = -1022 - 52 = -1074$.

| Kind | Significand $m$ | Exponent $e$ | Number of values |
|---|---|---|---|
| Normal | $2^{52} \leq m < 2^{53}$ | $-1074 \leq e \leq 971$ | $2^{64} - 2^{54}$ |
| Subnormal | $1 \leq m < 2^{52}$ | $e = -1074$ | $2^{53} - 2$ |

Together these account for $2^{64} - 2^{53} - 2$ finite nonzero values.
The smallest positive normal number has $m = 2^{52}$, so its value is
$2^{52} \cdot 2^{-1074} = 2^{-1022}$. The smallest positive subnormal
has $m = 1$, giving us $2^{-1074}$.

###### How rounding works

Just as $1/3$ repeats in decimal, $1/10$ repeats in binary. We have
room for only a finite number of digits, so `0.1` is an approximation.

When an exact result falls between two representable numbers, we pick
the **nearest** one. If both are equally close, we pick the one whose
significand $m$ ends in a binary `0`. This makes $m$ even. The rule is
called *round to nearest, ties to even*.

Why does adding `1` to $2^{53}$ give us $2^{53}$ again? The sum lies
exactly halfway between two consecutive representable numbers.

| Candidate | Significand $m$ | Last bit |
|---|---|---|
| $2^{53} = 2^{52} \cdot 2^1$ | $2^{52}$ | `0` (even) |
| $2^{53} + 2 = (2^{52} + 1) \cdot 2^1$ | $2^{52} + 1$ | `1` (odd) |

Both candidates are even integers. Only the **first significand** is
even, so $2^{53} + 1$ rounds to $2^{53}$.

###### Rounding near zero and infinity

- **Near zero**, we count zero once and treat its significand as even.
  If a nonzero result rounds to zero, it keeps its sign. For instance,
  $-2^{-1075}$ lies halfway between $-2^{-1074}$ and zero, so it rounds
  to `-0`.
- **At the upper and lower limits**, we consider two more candidates,
  $\pm 2^{1024} = \pm 2^{53} \cdot 2^{971}$. These hypothetical values
  also have even significands. If we round to either one, the result
  is `Infinity` or `-Infinity` with the corresponding sign. This is
  called *overflow*.
