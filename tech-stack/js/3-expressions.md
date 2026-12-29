<a id="readme-top"></a>

## Expressions and operators

An *expression* produces a value. In `2 + 3`, the `+` is the **operator**,
`2` and `3` are its **operands**, and the result is `5`.

For expressions with several operators, see the
[precedence table](#precedence-and-associativity).

### Arithmetic

| Operation | Expression | Result |
|---|---|---|
| Addition and subtraction | `7 + 2`, `7 - 2` | `9`, `5` |
| Multiplication and division | `7 * 2`, `7 / 2` | `14`, `3.5` |
| Remainder | `7 % 2` | `1` |
| Exponentiation <sup>ES2016</sup> | `7 ** 2` | `49` |
| Convert to a number | `+"7"` | `7` |
| Negate a value | `-(-7)` | `7` |

The binary `+` also [joins strings](./2-data-types.md#the-string-type).
For example, `"7" + 2` gives `"72"`.

**How many pairs can we make from seven items?** Both `7` and `3.5`
have the type `number`. To count whole pairs, we can drop the fractional
part of the quotient with `Math.trunc()` <sup>ES6</sup>.

```javascript
Math.trunc(7 / 2);  // 3
7 % 2;              // 1
Math.trunc(-7 / 2); // -3
-7 % 2;             // -1
```

Truncation moves toward zero. A nonzero remainder has the sign of the
dividend. With two `bigint` <sup>ES2020</sup> values, division already truncates (`7n / 2n`
gives `3n`).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Assignment and updates

An **assignment** stores a value and produces that value as its result.
Each row starts with `let n = 3`.

| Expression | What changes? | Result | Final `n` |
|---|---|---|---|
| `n = 5` | Assign `5` | `5` | `5` |
| `n += 2` | Add `2` and store the sum | `5` | `5` |
| `++n` | Prefix increment | `4` | `4` |
| `n++` | Postfix increment | `3` | `4` |
| `--n` | Prefix decrement | `2` | `2` |
| `n--` | Postfix decrement | `3` | `2` |

The **prefix** form gives us the new value. The **postfix** form
gives us the old value. Both update the variable.

Other arithmetic assignments include `-=`, `*=`, `/=` and `%=`.
Exponentiation also has an assignment form, `**=` <sup>ES2016</sup>.
A compound assignment evaluates its target **once**. In
`items[i++] += 2`, we advance `i` only once.

<details>
<summary><strong>Under the hood</strong> · Why can expanding <code>+=</code> change the answer?</summary>

JavaScript first works out **where to write**. It reads the value
at that location, adds `2` and writes the result back there.

```javascript
const items = [10, 20];
let i = 0;

items[i++] += 2;
items; // [12, 20]
i;     // 1
```

Starting over with the same inputs, `items[i++] = items[i++] + 2`
chooses index `0` for the write and index `1` for the read.
We end up with `[22, 20]` and `i` equal to `2`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparison and equality

| Test | Expression | Result |
|---|---|---|
| Less than or greater than | `3 < 4`, `3 > 4` | `true`, `false` |
| Allow equality | `3 <= 3`, `3 >= 3` | `true`, `true` |
| Strict equality and inequality | `3 === "3"`, `3 !== "3"` | `false`, `true` |
| Loose equality and inequality | `3 == "3"`, `3 != "3"` | `true`, `false` |

Use **strict equality** (`===`) when the types matter. Loose equality
(`==`) can convert values before comparing them. For instance,
`false == 0` and `"" == 0` both give `true`.

**What about `NaN` and signed zero?** `Object.is()` <sup>ES6</sup> differs from
`===` in two cases. `Object.is(NaN, NaN)` gives `true` and
`Object.is(+0, -0)` gives `false`.

**Is a number between two bounds?** Write `0 < n && n < 10`. In
`0 < n < 10`, the first comparison produces a boolean. The second
compares either `0` or `1` with `10`, so even `0 < 20 < 10` gives `true`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Truthiness and short-circuiting

A value is **falsy** when it converts to `false` in a condition.
The falsy primitives are `false`, `0`, `-0`, `0n` <sup>ES2020</sup>, `NaN`, `""`, `null`
and `undefined`. Nonempty strings such as `"false"` and empty arrays
such as `[]` are **truthy**.

| Operator | Expression | Result |
|---|---|---|
| Logical NOT | `!a` | `true` if `a` is falsy, otherwise `false` |
| Logical AND | `a && b` | `a` if it is falsy, otherwise `b` |
| Logical OR | `a \|\| b` | `a` if it is truthy, otherwise `b` |
| Nullish coalescing <sup>ES2020</sup> | `a ?? b` | `b` if `a` is `null` or `undefined`, otherwise `a` |
| Conditional | `test ? a : b` | `a` if the test is truthy, otherwise `b` |

**Short-circuiting** means we skip an expression once we know the
result. The conditional operator (`? :`) evaluates only the chosen branch.

```javascript
const stock = 0;

stock || 10;                   // 10
stock ?? 10;                   // 0
stock > 0 && 100 / stock;      // false
stock > 0 ? "Ready" : "Empty"; // "Empty"
```

Logical assignments <sup>ES2021</sup> follow the same rule. `a &&= b`, `a ||= b` and
`a ??= b` write to `a` only when the corresponding operator evaluates
`b`. Use parentheses when mixing `??` with `&&` or `||`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Optional chaining

If the value before `?.` <sup>ES2020</sup> is `null` or `undefined`, the chain stops
and gives us `undefined`. We can then supply a default with `??` <sup>ES2020</sup>.

```javascript
const user = { name: "Ada" };

user.address?.city ?? "Unknown"; // "Unknown"
user.phones?.[0];                // undefined
user.notify?.();                 // undefined
```

Each `?.` checks the value immediately before it. An optional call
still throws a `TypeError` if the value exists and cannot be called.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Other operators

| Expression | What does it do? |
|---|---|
| `typeof x` | Return a [type label](./2-data-types.md) such as `"number"`. |
| `"id" in book` | Check for an own or inherited property. |
| `delete book.id` | Attempt to remove the object's own `id` property. |
| `new Book()` | Call a [constructor](./8-classes.md) to create an instance. |
| `book instanceof Book` | Usually check for `Book.prototype` in the object's prototype chain. |
| `void f()` | Call `f` and produce `undefined` if the call succeeds. |
| `(a, b)` | Evaluate both expressions in order and produce the value of `b`. |

**Bitwise operators** work on individual bits. With `number` operands
they use 32-bit integers. For example, `5 & 3` gives `1` because
`101` and `011` share only the rightmost `1`.

| Operation | Expression | Result |
|---|---|---|
| AND, OR, exclusive OR | `5 & 3`, `5 \| 3`, `5 ^ 3` | `1`, `7`, `6` |
| Invert every bit | `~5` | `-6` |
| Shift left or right | `5 << 1`, `5 >> 1` | `10`, `2` |
| Shift right and fill with zeros | `-1 >>> 1` | `2147483647` |

All except `~` have assignment forms such as `&=` and `<<=`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Precedence and associativity

**Precedence** tells us how expressions group. In `2 + 3 * 4`, the
multiplication binds more tightly, so we get `14`. Parentheses let us
change the grouping to `(2 + 3) * 4`, which gives `20`.

| Higher to lower precedence | Operators |
|---|---|
| Access, call and construction | `.`, `[]`, `?.` <sup>ES2020</sup>, `()`, `new C()` |
| Construction without parentheses | `new C` |
| Postfix updates | `x++`, `x--` |
| Prefix operators | `++x`, `--x`, `!`, `~`, `+`, `-`, `typeof`, `void`, `delete`, [`await`](./10-asynchronous-code.md) <sup>ES2017</sup> |
| Exponentiation | `**` <sup>ES2016</sup> |
| Multiplication, division and remainder | `*`, `/`, `%` |
| Addition and subtraction | `+`, `-` |
| Shifts | `<<`, `>>`, `>>>` |
| Order and membership | `<`, `<=`, `>`, `>=`, `in`, `instanceof` |
| Equality | `===`, `!==`, `==`, `!=` |
| Bitwise AND | `&` |
| Bitwise exclusive OR | `^` |
| Bitwise OR | `\|` |
| Logical AND | `&&` |
| Logical OR and nullish coalescing | `\|\|`, `??` <sup>ES2020</sup> |
| Conditional, assignment and yield | `? :`, `=`, `+=` and other assignments, [`yield`](./7-collections.md#iterators-and-generators) <sup>ES6</sup> |
| Comma | `,` |

**Associativity** breaks ties. Subtraction groups from the left,
so `8 - 3 - 1` means `(8 - 3) - 1`. Exponentiation and assignment
group from the right, as in `2 ** (3 ** 2)` and `a = (b = 0)`.

Grouping and evaluation order are separate. In `f() + g() * h()`,
JavaScript calls `f`, `g` and `h` from left to right, then multiplies
the last two results before adding the first.

For a negative base, write `(-2) ** 2` (`4`). To negate the result,
write `-(2 ** 2)` (`-4`). Writing `-2 ** 2` is a syntax error.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Data types](./2-data-types.md) · [Contents](./README.md#contents) · [4. Variables](./4-variables.md) →
