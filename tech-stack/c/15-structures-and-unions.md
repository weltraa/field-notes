<a id="readme-top"></a>

## Structures and unions

A **structure** stores several fields together. A **union** gives
several fields the same storage. Use a structure for a product's
name **and** price. Use a union for a reading that holds a count
**or** a temperature.

### Defining and copying a structure <sup>C89</sup>

A product combines a short label and an integer price in cents.
Let's keep the old price while we prepare a sale.

`product.c` <sup>C89</sup>

```c
#include <stdio.h>

struct Product {
    char name[8];
    int cents;
};

int main(void)
{
    struct Product regular = { "tea", 250 };
    struct Product sale = regular;
    struct Product *tag = &sale;

    tag->cents = 200;
    printf("%s %d %d\n", sale.name, sale.cents, regular.cents); /* => tea 200 250 */
    return 0;
}
```

| Expression | Meaning |
|---|---|
| `struct Product` | The type. The semicolon after its closing brace completes the declaration. |
| `sale.cents` | Access a member of an object. |
| `tag->cents` | Access a member through a pointer. Equivalent to `(*tag).cents`. |
| `sale = regular` | Copy the member values, including the contents of the fixed array. |

A pointer member would copy the address. Both structures could
then refer to the same data. Functions can also receive and return
structures by value.

<details>
<summary><strong>Under the hood</strong> · Why can a structure take more space than its fields?</summary>

The compiler can insert unused bytes called **padding** between
members and at the end so the members meet their alignment
requirements. `sizeof(struct Product)` includes any padding.
`offsetof(struct Product, cents)` from `<stddef.h>` gives the
offset of `cents` in bytes.

C provides no `==` for whole structures. Compare the fields that
matter. A byte comparison with `memcmp` can see different padding
even when all the fields have equal values.

</details>

**Should a library publish the fields?** A caller that creates
an array of `struct Product` uses the size of each record to find
the next one. Adding a field can change that distance. Rebuild
both sides after a layout change. If the representation needs to
evolve independently, let the library keep the definition behind
an [opaque handle](./22-header-files-and-modular-programming.md#an-opaque-handle-c89).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Tracking the value in a union <sup>C89</sup>

Suppose `union Reading { int count; double temperature; };` holds
the latest reading. The members overlap. Storing a temperature
replaces the previous count.

| Operation | Example |
|---|---|
| Initialize the first member | `union Reading value = { 3 };` |
| Store a temperature | `value.temperature = 18.5;` |
| Read the stored temperature | `value.temperature` |
| Initialize another member by name <sup>C99</sup> | `union Reading value = { .temperature = 18.5 };` |

**How do we know which field to read?** Pair the union with an
[enumeration](./16-enumerations-and-typedef.md) in a structure.
A field such as `kind` records which member we last wrote.

Reading `value.count` just after writing `value.temperature` has
implementation-defined behavior <sup>C89</sup>. In <sup>C99</sup>,
it interprets the stored bytes as an `int`. Those bytes might not
represent a valid `int` at all. To convert the temperature, read
`value.temperature` and use a
[numeric conversion](./6-type-conversions-and-casting.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Designated initializers and compound literals <sup>C99</sup>

For the product above, we can choose the fields by name.

| Task | Example |
|---|---|
| Name the fields in any order | `struct Product tea = { .cents = 250, .name = "tea" };` |
| Leave the price at zero | `struct Product gift = { .name = "gift" };` |
| Replace an existing product | `tea = (struct Product){ .name = "tea", .cents = 200 };` |

`.cents = 250` is a **designated initializer**. The last row uses
a **compound literal**. The type in parentheses followed by braces
creates an unnamed object whose value we can assign or pass to a
function.

`special.c` <sup>C99</sup>

```c
#include <stdio.h>

struct Product {
    char name[8];
    int cents;
};

static void print_price(struct Product item)
{
    printf("%s: %d\n", item.name, item.cents);
}

int main(void)
{
    struct Product tea = { .cents = 250, .name = "tea" };

    print_price(tea); /* => tea: 250 */
    print_price((struct Product){ .name = "gift" }); /* => gift: 0 */
    return 0;
}
```

The first call uses a named product. The second creates one right
where we need it. Omitting `.cents` gives the gift a price of zero.

If we take its address, the object's lifetime matters. A compound
literal inside a function lives until execution leaves its enclosing
block. At file scope it lasts for the whole program.

**What about a function with several switches?** A call like
`ship(tea, 1, 0)` leaves the reader guessing. Give the options
names with `struct Shipping { int express; int insured; };`.
Then `ship(tea, (struct Shipping){ .express = 1 })` makes the
choice visible. This works well when zero is a sensible default
for each omitted option.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Flexible array members <sup>C99</sup>

A **flexible array member** lets one allocation hold a fixed header
followed by a variable amount of data. Here the final `char text[]`
has room for the label and its terminator.

`flexible_label.c` <sup>C99</sup>

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Label {
    size_t length;
    char text[];
};

int main(void)
{
    const char word[] = "tea";
    struct Label *label = malloc(sizeof *label + sizeof word);

    if (label == NULL) {
        return EXIT_FAILURE;
    }
    label->length = sizeof word - 1;
    memcpy(label->text, word, sizeof word);
    printf("%zu %s\n", label->length, label->text); /* => 3 tea */
    free(label);
    return 0;
}
```

- The array must be last, with at least one named member before it.
- `sizeof *label` includes the fixed part and possible padding.
  Add space for the elements. For a runtime length, check for
  [overflow before allocating](./18-dynamic-memory-management.md).
- Structure assignment doesn't reliably copy the extra data.
  Copy the payload explicitly into a sufficiently large allocation.
- A structure with a flexible array member cannot itself be an
  array element or a member of another structure.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [14. Multidimensional arrays](./14-multidimensional-arrays.md) · [Contents](./README.md#contents) · [16. Enumerations and typedef](./16-enumerations-and-typedef.md) →
