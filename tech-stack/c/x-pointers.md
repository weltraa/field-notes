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
[Function pointers](./19-function-pointers-and-callbacks.md) have
their own rules.

<p align='right'>(<a href='#top'>back to top</a>)</p>

<!-- TODO: needs a better explanation -->

### The restrict qualifier <sup>C99</sup>

If we access an object through a `restrict` pointer and the object is
modified during the same execution of the block, all reads and writes
to that object must go through that pointer or pointers derived from it.

The compiler can use this guarantee to optimize the code. Breaking it
causes undefined behavior.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---
