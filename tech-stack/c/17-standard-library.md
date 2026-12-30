<a id='top'></a>

## Standard library

### Finding a header

These 15 headers form the original ANSI C library. A header can
supply types, constants and macros as well as function declarations.

<table>
  <thead>
    <tr>
      <th>Task</th>
      <th>Include</th>
      <th>Look for</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Read, print or open a file</td>
      <td><code>&lt;stdio.h&gt;</code></td>
      <td>
        <code>FILE</code>, <code>fgets</code>, <code>fprintf</code>,
        <code>fopen</code>
      </td>
    </tr>
    <tr>
      <td>Work with strings and raw bytes</td>
      <td><code>&lt;string.h&gt;</code></td>
      <td>
        <code>strlen</code>, <code>strcmp</code>, <code>memcpy</code>,
        <code>memmove</code>
      </td>
    </tr>
    <tr>
      <td>Test or convert characters</td>
      <td><code>&lt;ctype.h&gt;</code></td>
      <td><code>isdigit</code>, <code>isspace</code>, <code>toupper</code></td>
    </tr>
    <tr>
      <td>Convert numbers, allocate, search or sort</td>
      <td><code>&lt;stdlib.h&gt;</code></td>
      <td>
        <code>strtol</code>, <code>malloc</code>, <code>bsearch</code>,
        <code>qsort</code>
      </td>
    </tr>
    <tr>
      <td>Measure objects and offsets</td>
      <td><code>&lt;stddef.h&gt;</code></td>
      <td>
        <code>size_t</code>, <code>ptrdiff_t</code>, <code>offsetof</code>,
        <code>NULL</code>
      </td>
    </tr>
    <tr>
      <td>Check integer limits</td>
      <td><code>&lt;limits.h&gt;</code></td>
      <td>
        <code>CHAR_BIT</code>, <code>INT_MAX</code>, <code>ULONG_MAX</code>
      </td>
    </tr>
    <tr>
      <td>Check floating-point precision and range</td>
      <td><code>&lt;float.h&gt;</code></td>
      <td>
        <code>DBL_DIG</code>, <code>DBL_EPSILON</code>, <code>DBL_MAX</code>
      </td>
    </tr>
    <tr>
      <td>Calculate roots, powers or angles</td>
      <td><code>&lt;math.h&gt;</code></td>
      <td><code>sqrt</code>, <code>pow</code>, <code>sin</code></td>
    </tr>
    <tr>
      <td>Inspect a documented error code</td>
      <td><code>&lt;errno.h&gt;</code></td>
      <td><code>errno</code>, <code>EDOM</code>, <code>ERANGE</code></td>
    </tr>
    <tr>
      <td>Check an internal assumption</td>
      <td><code>&lt;assert.h&gt;</code></td>
      <td><code>assert</code></td>
    </tr>
    <tr>
      <td>Read a variable argument list</td>
      <td><code>&lt;stdarg.h&gt;</code></td>
      <td>
        <code>va_list</code>, <code>va_start</code>, <code>va_arg</code>,
        <code>va_end</code>
      </td>
    </tr>
    <tr>
      <td>Measure time or format a date</td>
      <td><code>&lt;time.h&gt;</code></td>
      <td>
        <code>clock</code>, <code>time</code>, <code>difftime</code>,
        <code>strftime</code>
      </td>
    </tr>
    <tr>
      <td>Select conventions for numbers and text</td>
      <td><code>&lt;locale.h&gt;</code></td>
      <td><code>setlocale</code>, <code>localeconv</code></td>
    </tr>
    <tr>
      <td>Handle a signal</td>
      <td><code>&lt;signal.h&gt;</code></td>
      <td>
        <code>signal</code>, <code>raise</code>, <code>sig_atomic_t</code>
      </td>
    </tr>
    <tr>
      <td>Return to a saved execution point</td>
      <td><code>&lt;setjmp.h&gt;</code></td>
      <td><code>setjmp</code>, <code>longjmp</code></td>
    </tr>
  </tbody>
</table>

Include the header that declares each name you use. Depending on a
different header to include it indirectly can break a build on a
different system.

**Integer division.** For two `int` operands, `div` from `<stdlib.h>`
returns a `div_t` with two members. `quot` holds the quotient truncated
toward zero in both C89 and C99, and `rem` holds the remainder.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### More library facilities <sup>C99</sup>

These headers are available in C99 and absent from the original C89
library. The last three entered the standard between the two editions.

<table>
  <thead>
    <tr>
      <th>Header</th>
      <th>What can we do with it?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>&lt;stdbool.h&gt;</code></td>
      <td>
        Write <code>bool</code>, <code>true</code> and <code>false</code>.
      </td>
    </tr>
    <tr>
      <td><code>&lt;stdint.h&gt;</code></td>
      <td>
        Choose integers by width or range, such as <code>uint_least32_t</code>.
      </td>
    </tr>
    <tr>
      <td><code>&lt;inttypes.h&gt;</code></td>
      <td>
        Format, scan and convert integers with <code>PRI</code> and
        <code>SCN</code> macros or <code>strtoimax</code>.
      </td>
    </tr>
    <tr>
      <td><code>&lt;complex.h&gt;</code></td>
      <td>
        Work with complex numbers using <code>I</code>, <code>creal</code>,
        <code>cimag</code> and <code>cabs</code>.
      </td>
    </tr>
    <tr>
      <td><code>&lt;tgmath.h&gt;</code></td>
      <td>
        Select a real or complex math function based on the argument types.
      </td>
    </tr>
    <tr>
      <td><code>&lt;fenv.h&gt;</code></td>
      <td>Inspect supported floating-point exceptions and rounding modes.</td>
    </tr>
    <tr>
      <td><code>&lt;iso646.h&gt;</code></td>
      <td>
        Use alternative operator spellings such as <code>and</code> and
        <code>or</code>.
      </td>
    </tr>
    <tr>
      <td><code>&lt;wchar.h&gt;</code></td>
      <td>Work with wide strings and multibyte conversions.</td>
    </tr>
    <tr>
      <td><code>&lt;wctype.h&gt;</code></td>
      <td>Classify and transform wide characters.</td>
    </tr>
  </tbody>
</table>

Familiar headers grew too. Look for
[`snprintf`](./18-standard-input-and-output.md#formatting-into-a-buffer)
in `<stdio.h>`, [`va_copy`](./08-functions.md#forwarding-and-copying-arguments)
in `<stdarg.h>`, `strtof` and `strtoll` in `<stdlib.h>`, and `round`,
`isfinite` and `isnan` in `<math.h>`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [16. Typedef](./16-typedef.md) ·
[Contents](./README.md#contents) ·
[18. Standard input and output](./18-standard-input-and-output.md) →
