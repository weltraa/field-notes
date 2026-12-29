<a id="readme-top"></a>

## Numbers and conversions

We count rows with an `Int`. A file format might give us exactly
one byte for the same count. What should happen if we have 300 rows?

### Choosing a number

| Type | Use it for |
|---|---|
| `Int` | Counts, offsets and ordinary signed arithmetic. Its width follows the platform. |
| `UInt` | An unsigned machine word when an interface calls for one |
| `Int8`, `Int16`, `Int32`, `Int64`, `Int128` | Signed fields with a specified width |
| `UInt8` through `UInt128` | Unsigned fields, including bytes and bit masks |
| `Float`, `Double` | Approximate values with 32 or 64 bits of storage |

`Int.bitWidth`, `Int.min` and `Int.max` describe the current target.
Use `Int` even for many nonnegative counts. Subtracting a larger
count from a smaller one can then give us a negative difference.

`Byte.swift`

```swift
let rows = 300
print(UInt8.min, UInt8.max) // => 0 255
print(UInt8(exactly: rows) == nil) // => true
print(UInt8(clamping: rows)) // => 255
print(UInt8(truncatingIfNeeded: rows)) // => 44
print(String(0b1111_0000, radix: 16)) // => f0
```

- Use `exactly:` to reject an out-of-range input. It gives us an
  [optional](./6-optionals.md). Plain `UInt8(rows)` would trap here.
- Clamp a signal when the nearest endpoint is meaningful. Truncate
  when the format deliberately keeps only the low bits. Either
  choice would give the wrong row count.
- `0b`, `0o` and `0x` introduce binary, octal and hexadecimal
  literals. Underscores group digits for the reader.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Arithmetic and overflow

`Counter.swift`

```swift
let last = UInt8.max
let next = last.addingReportingOverflow(1)
print(next.partialValue, next.overflow) // => 0 true
print(last &+ 1) // => 0
print(-7 / 3, -7 % 3) // => -2 -1
```

Ordinary integer addition, subtraction and multiplication trap on
overflow in checked builds, including `-O`. Use the reporting
operations to handle overflow, or `&+`, `&-` and `&*` when wrapping
is the algorithm. Integer division truncates toward zero. A nonzero
remainder has the dividend's sign. Guard against a zero divisor and
the unrepresentable signed quotient `Int.min / -1`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Floating point

`Readings.swift`

```swift
import Foundation

let reading = 0.1 + 0.2
print(reading == 0.3) // => false
print(abs(reading - 0.3) < 0.0001) // => true
print(Int(3.9), Int(3.9.rounded())) // => 3 4
print(Int(exactly: 3.9) == nil) // => true
print(Double.nan.isNaN, Double.infinity.isFinite) // => true false
```

We import the cross-platform **Foundation** library here to link
the math functions used by `rounded()` on Linux.

Choose the tolerance from the measurement. A fixed absolute error
can work near zero. Over a wide range, also consider error relative
to the size of the inputs. Use integer cents for exact whole-cent
calculations and decide how to round fractional cents.

<details>
<summary><strong>Under the hood</strong> · Why do we lose precision?</summary>

Binary floating point stores a finite number of significant bits.
Even a short decimal such as `0.1` has a repeating expansion in
binary. A large integer can lose low bits on conversion to `Double`
too. Use `Double(exactly:)` when the conversion must preserve it.

`Int(reading)` discards the fractional part and requires a finite
value whose truncated result fits. To round untrusted input safely,
use `Int(exactly: reading.rounded())` and handle `nil`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Variables, constants and type inference](./2-variables-constants-and-type-inference.md) · [Contents](./README.md#contents) · [4. Operators and expressions](./4-operators-and-expressions.md) →
