<a id='top'></a>

## Pointers

A *pointer* can hold the address of another object. When we follow the pointer
to read or change that object, we **dereference** it.

### Addresses and values

| Expression | Meaning |
|---|---|
| `int* p` in a declaration | Declare `p` as a pointer to an `int`. |
| `&n` | Take the address of `n`. |
| `p` | Read the address stored in the pointer. |
| `*p` | Access the integer at that address. |
| `&p` | Take the address of the pointer itself. Its type here is `int**`. |

**Where does the star go?** In `int *p, n;` only `p` is a pointer.
Write `int *p, *q;` for two pointers, or declare them separately.

**Passing pointers to functions**

C passes arguments **by value**. If `p` points to an `int` and we pass
`p` to a function with parameter `int* q`, the function receives a copy
of the address stored in `p`.

- Assigning to `*q` changes the integer both pointers refer to.
- Assigning to `q` changes only the function's local copy of the pointer.

To change the caller's pointer `p` itself, pass `&p` to a function
with parameter `int** pp`. Assigning to `*pp` then updates `p`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading pointer types

Before the `*`, `const` prevents us from modifying the object through
`p`. After the `*`, it prevents us from assigning a new address to `p`.

<table>
  <thead>
    <tr>
      <th>Type of <code>p</code></th>
      <th>Read as</th>
      <th>Can we assign to <code>p</code>?</th>
      <th>Can we assign to <code>*p</code>?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>int*</code></td>
      <td>Pointer to an integer</td>
      <td>Yes</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>const int*</code></td>
      <td>Pointer to a constant integer</td>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>int* const</code></td>
      <td>Constant pointer to an integer</td>
      <td>No</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>const int* const</code></td>
      <td>Constant pointer to a constant integer</td>
      <td>No</td>
      <td>No</td>
    </tr>
  </tbody>
</table>

`const int*` and `int const*` mean the same thing. If the original
object is a plain `int`, we can still modify it by its own name.

A `void*` can hold the address of an object. C allows conversion
from `int*` to `void*` and back without a cast. Preserve qualifiers
by using `const void*` for a `const int*`.
[Function pointers](./08-functions.md#function-pointers) have
their own rules.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### The restrict qualifier <sup>C99</sup>

`restrict` tells the compiler how we will access an object during
one execution of a block. For a function parameter, the guarantee
applies to each call.

- If the object is only read, independent pointers may read it.
- If we access the object through a restricted pointer and the object
  is modified, every read and write must use that pointer or a pointer
  derived from it.

The compiler can use this guarantee to optimize the code. Violating
it causes undefined behavior.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Pointer arithmetic

C defines `p[i]` as `*(p + i)`. The offset `i` counts **elements**.
For an `int*`, one step spans one `int`. For a pointer to a row of
three integers, one step spans the whole row. Multiplying the offset
by `sizeof *p` would scale it twice.

An index can be negative if it still selects an element of the same
array. If `p` points to `nums[1]`, then `p[-1]` refers to `nums[0]`.

We can add or subtract an integer offset. C disallows adding two
pointers and performing arithmetic on `void*` or function pointers.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Traversing an array

For an array `nums` of `n` elements, `nums + n` points **one past the
end**. To traverse the range `[first, end)`, start at `first` and stop
as soon as `p == end`.

```c
int nums[] = { 3, 5, 2 };
int *p = nums;
int *end = nums + sizeof nums / sizeof nums[0];
int sum = 0;

while (p != end) {
  sum += *p;
  ++p;
}
```

To walk backward, start at `end`. While `p != nums`, decrement `p`
**before** reading `*p`.

Dereferencing `end` has **undefined behavior**. So does forming a
pointer before the first element or beyond `end`, even if we never
dereference it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Subtracting and comparing pointers

When working with arrays, subtract or order pointers (`<`, `<=`, `>`,
`>=`) only within the same array, including its one-past position.
Equality tests (`==`, `!=`) also work with compatible pointers into
different arrays.

`end - first` gives the signed distance in **elements**. The result
must fit in `ptrdiff_t`, a signed integer type defined in `<stddef.h>`.
Use `%td` <sup>C99</sup> to print it. C89 has no dedicated conversion.

If `p` points to an element of the array `nums`, `p - nums` gives
that element's zero-based index.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Incrementing a pointer or an element

Postfix `++` binds more tightly than unary `*`, so `*p++` means
`*(p++)`. Parentheses in `(*p)++` apply the increment to the element.

| Expression | What changes? | Value produced |
|---|---|---|
| `*p++` | `p` advances | Value at the original position |
| `*++p` | `p` advances | Value at the new position |
| `(*p)++` | `*p` increases by one | Original value of the element |
| `++(*p)` | `*p` increases by one | Updated value of the element |

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [09. Arrays](./09-arrays.md) ·
[Contents](./README.md#contents) ·
[11. Characters and strings](./11-characters-and-strings.md) →
