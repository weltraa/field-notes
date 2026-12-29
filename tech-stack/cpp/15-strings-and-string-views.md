<a id="readme-top"></a>

## Strings and string views

A `std::string` owns its characters. A `std::string_view` borrows
a range of characters. The first question to ask is **who keeps
the text alive?**

### Choosing a text type

| Task | Use | Header |
|---|---|---|
| Build, edit or save a name | `std::string` | `<string>` |
| Read a name during a call | `std::string_view` by value | `<string_view>` |
| Keep a slice of an existing string | `std::string_view` while the storage stays valid | `<string_view>` |
| Pass a terminated string to a C function | `name.c_str()` on a `std::string` | `<string>` |

`auto name = "tea";` deduces a pointer to constant characters.
Write `std::string name{"tea"};` for an editable copy or
`constexpr std::string_view name{"tea"};` for a view of the literal.

`size()` counts `char` elements. In UTF-8, a single visible character
can occupy several of them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading part of a string

Suppose a label contains a product name followed by a colon and
a size. We only need the product name to look up its price.

`product_name.cpp`

```cpp
#include <print>
#include <string>
#include <string_view>

constexpr std::string_view product_name(std::string_view label)
{
    return label.substr(0, label.find(':'));
}

int main()
{
    const std::string label{"tea:large"};
    const auto name = product_name(label);

    std::println("{}", name);                   // => tea
    std::println("{}", product_name("milk"));   // => milk
    std::println("{}", label.contains("large")); // => true
}
```

- `find` gives the index of the first match. If the colon is
  missing, it returns `std::string_view::npos`.
- `substr(start, count)` limits the count to the available characters.
  A count of `npos` takes everything from `start` to the end.
- A start past the end throws `std::out_of_range`. Check `npos`
  before adding one to a search result to get the next position.

<details>
<summary><strong>Under the hood</strong> · How much text did we copy?</summary>

A view typically holds an address and a length. Finding the colon
can scan the entire label. Taking a slice of the view takes constant
time and copies no characters. Calling `label.substr(0, 3)` on the
owning string would create a new string containing three characters.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping a view valid

| Expression | What happens? |
|---|---|
| `std::string_view view{label};` | Borrows the characters in `label`. |
| `auto part = view.substr(0, 3);` | Borrows the same storage. |
| `std::string saved{part};` | Copies the characters into an independent string. |
| `std::string_view bad = label.substr(0, 3);` | The temporary string dies at the semicolon. The view dangles. |

The example returns a view into its argument. Saving the result of
`product_name(std::string{"tea:large"})` would leave the same dangling
view. If a result must outlive the input, return an owning string.

**Can we pass `name.data()` to a C function?** A slice might have
more text after its last character. In our example, a function that
reads until zero would continue into `:large`. Supply the length
when possible, or create a terminated copy.

**What should a public function accept?** `void print_label(std::string_view text)`
can read a literal, string or slice during the call. A queue that
keeps the label for later can take `void enqueue(std::string text)`
and move `text` into its storage. Callers with a string they still
need pay for a copy. Callers handing over a temporary can transfer
its storage. Document when the queue takes ownership.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building a string

Use `append` or `+=` to extend a string and `push_back` to add one
character. If we know the approximate final size of a large result,
`reserve` can reduce repeated allocations. It leaves `size()` unchanged.
Use `resize` when the number of elements itself should change.

A growing string can relocate its characters. Finish building it
before taking views, pointers or iterators into it. Even a view
that stays valid keeps its original length.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [14. Arrays and spans](./14-arrays-and-spans.md) · [Contents](./README.md#contents) · [16. Enumerations and type aliases](./16-enumerations-and-type-aliases.md) →
