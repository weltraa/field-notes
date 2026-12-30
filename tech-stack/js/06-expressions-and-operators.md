<a id='top'></a>

## Expressions and operators

An **expression** produces a value. In `2 + 3`, the operator `+` acts on
two operands, `2` and `3`, and produces `5`.

### Arithmetic

| Operation | Expression | Result |
|---|---|---|
| Addition and subtraction | `7 + 2`, `7 - 2` | `9`, `5` |
| Multiplication and division | `7 * 2`, `7 / 2` | `14`, `3.5` |
| Remainder | `-7 % 2` | `-1` |
| Exponentiation <sup>ES2016</sup> | `7 ** 2` | `49` |
| Unary plus and negation | `+"7"`, `-(-7)` | `7`, `7` |

`Math.trunc(-7 / 2)` <sup>ES6</sup> drops the fractional part toward
zero and gives `-3`. A nonzero remainder has the sign of the dividend.
BigInt division <sup>ES2020</sup> already truncates. `7n / 2n` gives `3n`.

**Coercion** is an implicit type conversion. Binary `+` converts objects
to primitives first. If either primitive is a string, `+` concatenates.
Otherwise it performs numeric addition.

```js
"7" + 2;  // "72"
"7" - 2;  // 5
+"7" + 2; // 9
```

Mixing Number and BigInt in arithmetic throws a `TypeError`. Unary `+`
also throws on a BigInt.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Assignment and updates

An assignment stores a value and produces that value. Each expression
starts with `let n = 3;`.

| Expression | Operation | Result | Final `n` |
|---|---|---|---|
| `n = 5` | Assignment | `5` | `5` |
| `n += 2` | Compound assignment | `5` | `5` |
| `++n` | Prefix increment | `4` | `4` |
| `--n` | Prefix decrement | `2` | `2` |
| `n++` | Postfix increment | `3` | `4` |
| `n--` | Postfix decrement | `3` | `2` |

Prefix updates produce the new value. Postfix updates produce the old
value. Other arithmetic assignments include `-=`, `*=`, `/=`, `%=` and `**=`.

A compound assignment evaluates its target **once**. In `nums[i++] += 2`
the read and write use the same index. Rewriting it as
`nums[i++] = nums[i++] + 2` increments `i` twice and reads the next element.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparison and equality

| Test | Operators | Example |
|---|---|---|
| Order | `<`, `<=`, `>`, `>=` | `3 <= 3` is `true`. |
| Strict equality | `===`, `!==` | `3 === "3"` is `false`. |
| Loose equality | `==`, `!=` | `3 == "3"` is `true`. |

Strict equality compares without coercion. Objects compare equal only
by identity. Loose equality can convert operands, so `false == 0` and
`"" == 0` are both true.

`Object.is` <sup>ES6</sup> differs from `===` in two cases. It treats
`NaN` as equal to itself and distinguishes `+0` from `-0`.

Two strings compare lexicographically, so `"10" < "2"` is true.
For a numeric interval, use `0 < n && n < 10`. In `0 < n < 10` the
first result is a boolean, which becomes `0` or `1` in the second test.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Truthiness and short-circuiting

A **falsy** value converts to `false` in a condition. The falsy primitives
are `false`, `0`, `-0`, `0n`, `NaN`, `""`, `null` and `undefined`.
Nonempty strings such as `"false"` and empty arrays are **truthy**.

| Expression | Result |
|---|---|
| `!a` | `true` if `a` is falsy, otherwise `false`. |
| `a && b` | `a` if falsy, otherwise `b`. |
| `a \|\| b` | `a` if truthy, otherwise `b`. |
| `a ?? b` | `b` if `a` is `null` or `undefined`, otherwise `a`. |
| `test ? a : b` | `a` if the test is truthy, otherwise `b`. |

**Short-circuiting** skips an operand once the result is known. The
conditional operator evaluates only the chosen branch. Nullish
coalescing (`??`) <sup>ES2020</sup> preserves values such as `0`.
Use parentheses when mixing `??` with `&&` or `||`.

```js
0 || 10; // 10
0 ?? 10; // 0
```

Logical assignments <sup>ES2021</sup> follow the same rules. `a &&= b`,
`a ||= b` and `a ??= b` write to `a` only when they evaluate `b`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Optional chaining

The operator `?.` <sup>ES2020</sup> checks the value immediately before
it. If that value is `null` or `undefined`, evaluation of the continuous
chain stops and produces `undefined`.

```js
const data = {};
data.point?.x ?? 0; // 0
data.values?.[0];   // undefined
data.reset?.();     // undefined
```

An optional call still throws a `TypeError` if the value is present
and cannot be called.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Other operators

| Expression | Meaning |
|---|---|
| `typeof x` | Return a type label such as `"number"`. |
| `x instanceof C` | Usually test for `C.prototype` in the prototype chain. |
| `"id" in obj` | Check for an own or inherited property. |
| `delete obj.id` | Attempt to remove an own property. |
| `new C()` | Invoke a constructor to create an instance. |
| `void f()` | Call `f` and produce `undefined` if it returns. |
| `(a, b)` | Evaluate `a`, then `b`, and produce the value of `b`. |

`typeof null` returns `"object"` and `typeof` on a function returns
`"function"`. An undeclared name gives `"undefined"` with `typeof`.
A binding in its
[temporal dead zone](./05-variables.md#hoisting-and-the-temporal-dead-zone)
still throws a `ReferenceError`. A constructor can customize `instanceof`
with `Symbol.hasInstance`.

**Bitwise operators** use 32-bit integers with Number operands.

| Operation | Expression | Result |
|---|---|---|
| AND, OR, exclusive OR | `5 & 3`, `5 \| 3`, `5 ^ 3` | `1`, `7`, `6` |
| Invert bits | `~5` | `-6` |
| Shift left or right | `5 << 1`, `5 >> 1` | `10`, `2` |
| Zero-fill right shift | `-1 >>> 1` | `2147483647` |

The binary forms also support compound assignment, as in `&=` or `<<=`.
BigInt supports all of these operators except `>>>`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Precedence and associativity

**Precedence** determines grouping. In `2 + 3 * 4`, multiplication binds
first, giving `14`. Parentheses change the result to `20` in `(2 + 3) * 4`.

| Higher to lower precedence | Operators |
|---|---|
| Access, calls and construction | `.`, `[]`, `?.`, `()`, `new C()` |
| Construction without parentheses | `new C` |
| Postfix updates | `x++`, `x--` |
| Prefix | `++`, `--`, `!`, `~`, `+`, `-`, `typeof`, `void`, `delete`, `await` |
| Exponentiation | `**` |
| Multiplicative | `*`, `/`, `%` |
| Additive | `+`, `-` |
| Shifts | `<<`, `>>`, `>>>` |
| Order and membership | `<`, `<=`, `>`, `>=`, `in`, `instanceof` |
| Equality | `===`, `!==`, `==`, `!=` |
| Bitwise AND | `&` |
| Bitwise exclusive OR | `^` |
| Bitwise OR | `\|` |
| Logical AND | `&&` |
| Logical OR and nullish coalescing | `\|\|`, `??` |
| Conditional, assignment, yield | `? :`, `=`, compound assignments, `yield` |
| Comma | `,` |

**Associativity** resolves ties. Subtraction groups from the left, as in
`(8 - 3) - 1`. Exponentiation and assignment group from the right, as in
`2 ** (3 ** 2)` and `a = (b = 0)`.

Write `(-2) ** 2` for a negative base or `-(2 ** 2)` to negate the result.
The unparenthesized form `-2 ** 2` is a syntax error.

Operands are evaluated from left to right. In `f() + g() * h()`, the
calls run in the order `f`, `g`, `h` before multiplication and addition.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [05. Variables](./05-variables.md) ·
[Contents](./README.md#contents) ·
[07. Control flow](./07-control-flow.md) →
