<a id='top'></a>

## Expressions

<!-- TODO: "clarify changes something or does both." -->
An *expression* can combine literals and operators to compute a **value**.

### Literals

The spelling of a constant helps determine its type.

<table>
  <thead>
    <tr>
      <th>Spelling</th>
      <th>Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>26</code>, <code>032</code>, <code>0x1A</code></td>
      <td>The same integer in decimal, octal and hexadecimal</td>
    </tr>
    <tr>
      <td><code>26U</code>, <code>26L</code>, <code>26UL</code></td>
      <td>
        <code>unsigned int</code>, <code>long</code> and
        <code>unsigned long</code> for this value
      </td>
    </tr>
    <tr>
      <td><code>26LL</code>, <code>26ULL</code> <sup>C99</sup></td>
      <td><code>long long</code> and <code>unsigned long long</code></td>
    </tr>
    <tr>
      <td><code>1.5</code>, <code>15e-1</code></td>
      <td>Two spellings of the same <code>double</code></td>
    </tr>
    <tr>
      <td><code>1.5f</code>, <code>1.5L</code></td>
      <td><code>float</code> and <code>long double</code>, respectively</td>
    </tr>
    <tr>
      <td><code>0x1.8p+1</code> <sup>C99</sup></td>
      <td>Hexadecimal floating constant, 1.5 × 2<sup>1</sup> = 3.0</td>
    </tr>
    <tr>
      <td><code>'A'</code></td>
      <td>Character constant of type <code>int</code></td>
    </tr>
    <tr>
      <td><code>L'A'</code></td>
      <td>Wide character constant of type <code>wchar_t</code></td>
    </tr>
    <tr>
      <td><code>"A"</code></td>
      <td>
        A <a href='./13-characters-and-strings.md'>string literal</a> containing
        <code>'A'</code> and a terminating zero
      </td>
    </tr>
    <tr>
      <td><code>L"ABC"</code></td>
      <td>Wide string literal stored as an array of <code>wchar_t</code></td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> Integer and floating-point suffixes accept uppercase and lowercase
> letters. Prefer uppercase `L` to avoid confusion with the digit `1`.
> The `long long` suffix <sup>C99</sup> must be either `LL` or `ll`.

**Watch the leading zero.** `010` means eight. Both `8` and `9`
are invalid digits in an octal integer constant.

**What if a decimal integer has no suffix?** C tries `int` and
then `long`, taking the first type that can hold the value. If
neither fits, the next candidate changes from `unsigned long`
<sup>C89</sup> to `long long` <sup>C99</sup>. On a system with
32-bit `int` and `long`, that can change the type of `3000000000`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Operators

**Precedence and associativity**

Read from strongest to weakest. A row groups left to right unless
the last column says otherwise.

<table>
  <thead>
    <tr>
      <th>Group</th>
      <th>Operators</th>
      <th>Grouping</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Postfix</td>
      <td>
        <code>()</code> <code>[]</code> <code>.</code> <code>-&gt;</code>
        <code>++</code> <code>--</code>
      </td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Prefix, unary and cast</td>
      <td>
        <code>++</code> <code>--</code> <code>+</code> <code>-</code>
        <code>!</code> <code>~</code> <code>*</code> <code>&amp;</code>
        <code>sizeof</code> <code>(type)</code>
      </td>
      <td>Right</td>
    </tr>
    <tr>
      <td>Multiplicative</td>
      <td><code>*</code> <code>/</code> <code>%</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Additive</td>
      <td><code>+</code> <code>-</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Shift</td>
      <td><code>&lt;&lt;</code> <code>&gt;&gt;</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Relational</td>
      <td>
        <code>&lt;</code> <code>&lt;=</code> <code>&gt;</code>
        <code>&gt;=</code>
      </td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Equality</td>
      <td><code>==</code> <code>!=</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Bitwise AND</td>
      <td><code>&amp;</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Bitwise XOR</td>
      <td><code>^</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Bitwise OR</td>
      <td><code>|</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Logical AND</td>
      <td><code>&amp;&amp;</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Logical OR</td>
      <td><code>||</code></td>
      <td>Left</td>
    </tr>
    <tr>
      <td>Conditional</td>
      <td><code>? :</code></td>
      <td>Right</td>
    </tr>
    <tr>
      <td>Assignment</td>
      <td>
        <code>=</code> <code>+=</code> <code>-=</code> <code>*=</code>
        <code>/=</code> <code>%=</code> <code>&lt;&lt;=</code>
        <code>&gt;&gt;=</code> <code>&amp;=</code> <code>^=</code>
        <code>|=</code>
      </td>
      <td>Right</td>
    </tr>
    <tr>
      <td>Comma</td>
      <td><code>,</code></td>
      <td>Left</td>
    </tr>
  </tbody>
</table>

<p align='right'>(<a href='#top'>back to top</a>)</p>

#### Arithmetic

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |

>[!NOTE]
> The `%` operator requires integer operands.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparison, logical and conditional operators

| Category | Operator | Operation |
|---|---|---|
| Equality | `==`, `!=` | Equal to, not equal to |
| Relational | `<`, `<=`, `>`, `>=` | Compare the order of two values |
| Logical | `!` | NOT |
| Logical | `&&` | AND |
| Logical | `\|\|` | OR |
| Conditional | `?:` | Select one of two expressions |

In numeric conditions, zero is false and any nonzero value is true.
Comparison and logical operators produce an `int` with value `0` or `1`.

**Short-circuit evaluation**

Both `&&` and `||` evaluate the left operand first.

- `&&` skips the right operand when the left operand is false.
- `||` skips the right operand when the left operand is true.

**Range checks**

Use `0 < n && n <= 10` to test a range. C reads `0 < n <= 10` as
`(0 < n) <= 10`, which is always true because both `0` and `1`
are less than or equal to `10`.

**Conditional operator**

In `condition ? a : b`, C evaluates `a` if the condition is true or
`b` if it is false. Only the selected expression is evaluated.
The result can have a type other than `int`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Assignment, increment and decrement operators

| Operators | Operation |
|---|---|
| `=` | Simple assignment |
| `+=`, `-=`, `*=`, `/=`, `%=` | Compound arithmetic assignment |
| `<<=`, `>>=` | Compound shift assignment |
| `&=`, `^=`, `\|=` | Compound bitwise assignment |
| `++` | Increment by one |
| `--` | Decrement by one |

An assignment expression stores a value in an object and produces
the stored value. Updating the object is a **side effect**.

**Compound assignment**

A compound assignment applies an operation and stores the result
back in the same object. It evaluates the left operand **only once**.

**Prefix and postfix**

Both forms of `++` and `--` update the operand. The form determines
which value the expression produces.

- **Prefix** (`++i`, `--i`) produces the updated value.
- **Postfix** (`i++`, `i--`) produces the original value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---
