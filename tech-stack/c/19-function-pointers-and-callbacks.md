<a id="readme-top"></a>

## Function pointers and callbacks

A **function pointer** lets us choose which function to call at
runtime. A **callback** is a function we pass to another function
so it can call us back when it needs a decision.

### Reading the declaration <sup>C89</sup>

Start at the name and work outward. Parentheses change what the
`*` belongs to.

| Declaration | What is `check`? |
|---|---|
| `int check(int);` | A function taking an `int` and returning an `int`. |
| `int *check(int);` | A function taking an `int` and returning a pointer to `int`. |
| `int (*check)(int);` | A pointer to a function taking and returning an `int`. |
| `int (*check[3])(int);` | An array of three such pointers. |

Given a suitable function named `is_even`, the assignment
`check = is_even;` stores its address in the pointer.
`check = &is_even;` works too. Use `check(4)` or `(*check)(4)`
to call it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing a rule to a function <sup>C89</sup>

Suppose we need to count even numbers today and negative numbers
tomorrow. We can reuse the loop and pass in the test.

`matches.c` <sup>C89</sup>

```c
#include <stdio.h>

typedef int (*Test)(int);

static int is_even(int value)
{
    return value % 2 == 0;
}

static int is_negative(int value)
{
    return value < 0;
}

static size_t count_matches(const int values[], size_t count, Test test)
{
    size_t i;
    size_t matches = 0;

    for (i = 0; i < count; ++i) {
        if (test(values[i])) {
            ++matches;
        }
    }
    return matches;
}

int main(void)
{
    int values[] = { -2, 1, 4 };
    size_t count = sizeof values / sizeof values[0];
    size_t evens = count_matches(values, count, is_even);
    size_t negatives = count_matches(values, count, is_negative);

    printf("%lu\n", (unsigned long)evens);     /* => 2 */
    printf("%lu\n", (unsigned long)negatives); /* => 1 */
    return 0;
}
```

The [`typedef`](./16-enumerations-and-typedef.md) gives the pointer
type a name. Passing `is_even` lets the loop call it for each item.
Passing `is_even(4)` would give the loop a single integer result.

For our tiny counts, converting to `unsigned long` lets us print
with `%lu`. Use `%zu` <sup>C99</sup> to print `size_t` directly.

<details>
<summary><strong>Under the hood</strong> · What does a function pointer remember?</summary>

The pointer identifies the function to call. It doesn't capture
local variables from the caller. A separate argument can carry
the state that changes between calls.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing context to a callback <sup>C89</sup>

Which items can we buy in order before the next one costs too
much? Pass the budget as **context**. The loop hands it to the
callback without needing to know what it contains.

`budget.c` <sup>C89</sup>

```c
#include <stdio.h>

typedef int (*Accept)(unsigned int price, void *context);

static int spend(unsigned int price, void *context)
{
    unsigned int *left = context;

    if (price > *left) {
        return 0;
    }
    *left -= price;
    return 1;
}

static size_t buy(const unsigned int prices[], size_t count,
                  Accept accept, void *context)
{
    size_t i;

    for (i = 0; i < count; ++i) {
        if (!accept(prices[i], context)) {
            break;
        }
    }
    return i;
}

int main(void)
{
    unsigned int prices[] = { 3, 4, 2 };
    unsigned int budget = 5;
    size_t count = sizeof prices / sizeof prices[0];
    size_t bought = buy(prices, count, spend, &budget);

    printf("%lu %u\n", (unsigned long)bought, budget); /* => 1 2 */
    return 0;
}
```

- **Order and stopping rule.** We spend 3, then decline 4.
  Returning zero stops the loop, so we never try the last item.
- **Type and lifetime.** `spend` expects a writable `unsigned int`.
  `buy` keeps no pointer after it returns, so a local budget works.
- **Reentrancy.** Another callback could call `buy` again with a
  separate budget. Each call has its own loop index and context.

If an API saves callbacks for later, document when they stop.
Keep the context alive until the last callback finishes, including
any call already in progress when we unregister.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sorting with `qsort` <sup>C89</sup>

`qsort` from `<stdlib.h>` knows how to rearrange elements.
The comparator tells it which element belongs first.

`sort.c` <sup>C89</sup>

```c
#include <stdio.h>
#include <stdlib.h>

static int compare_ints(const void *left, const void *right)
{
    const int *a = left;
    const int *b = right;

    return (*a > *b) - (*a < *b);
}

int main(void)
{
    int values[] = { 9, 2, 5 };
    size_t count = sizeof values / sizeof values[0];

    qsort(values, count, sizeof values[0], compare_ints);
    printf("%d %d %d\n", values[0], values[1], values[2]); /* => 2 5 9 */
    return 0;
}
```

| Comparator result | Meaning |
|---|---|
| Negative | Put the left element first. |
| Zero | The two elements compare equal. |
| Positive | Put the right element first. |

**Why not return `*a - *b`?** Subtracting two distant integers
can overflow. Each comparison above gives 0 or 1, so the difference
is always −1, 0 or 1.

Keep the comparison consistent and leave the elements unchanged.
Equal elements may finish in a different relative order. Once
sorted, we can reuse the same comparator with `bsearch`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Matching signatures <sup>C89</sup>

- Check a possibly null callback before calling it.
- Match the callback's parameter and return types. A cast can hide
  a mismatch from the compiler. Calling through an incompatible
  function pointer has undefined behavior.
- `void *` carries **object** pointers, such as the addresses of
  the integers above. For functions, keep a function pointer of
  the right type in both C89 and C99.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [18. Dynamic memory management](./18-dynamic-memory-management.md) · [Contents](./README.md#contents) · [20. Variadic functions](./20-variadic-functions.md) →
