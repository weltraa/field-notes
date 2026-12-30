<a id='top'></a>

## Strings and string views

A `std::string` <sup>C++98</sup> owns its characters. A
`std::string_view` <sup>C++17</sup> borrows a sequence of characters.

### Choosing a text type

| Declaration | Meaning |
|---|---|
| `auto s = "abc";` | A `const char*` pointing into the literal. |
| `std::string s{"abc"};` | An editable copy of the text. |
| `std::string_view s{"abc"};` | A view of the literal. |

A string literal has static storage duration. For both library types,
`size()` counts `char` elements. A single visible character in UTF-8 can
occupy several of them.

Inside a function, `using namespace std::literals::string_view_literals;`
enables the `sv` suffix <sup>C++17</sup>. The literal `"abc"sv` produces a
`std::string_view` with length three.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading part of a string

`find` returns the position of the first match or `std::string_view::npos`
if absent. `substr(start, count)` limits the count to the available text,
so a count of `npos` takes everything from `start` to the end.

```cpp
#include <print>
#include <string>
#include <string_view>

constexpr std::string_view key(std::string_view text)
{
    return text.substr(0, text.find('='));
}

int main()
{
    const std::string line{"width=80"};
    const auto name = key(line);

    std::println("{}", name);               // => width
    std::println("{}", key("height"));      // => height
    std::println("{}", line.contains('=')); // => true
}
```

Use `contains` <sup>C++23</sup> for a yes-or-no search. Check for `npos`
before adding one to a position. A start past the end throws
`std::out_of_range`.

Finding the separator can scan the entire input. Slicing a view takes
constant time and copies no characters. Calling `line.substr(0, 5)` on
the owning string creates a new string.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping a view valid

A view typically holds an address and a length. The result of `key(line)`
depends on the storage in `line`. Saving `key(std::string{"width=80"})`
would leave a dangling view when the temporary dies at the semicolon.
The same risk applies to a view initialized from `line.substr(0, 5)`.

Take `std::string_view` by value to read text during a call. For a
function that keeps the text, accept a `std::string` by value and
[move](./25-copy-and-move-semantics.md) it into storage. Document any
borrow that survives the call.

`name.data()` need not end with a null character at `name.size()`. A C
function reading until zero would also see `=80` here. Pass the length
when possible, or create a `std::string saved{name};` and pass
`saved.c_str()` while the copy remains valid.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Building a string

Use `append` or `+=` for text and `push_back` for one character.
`reserve` requests capacity without changing the length. Use `resize`
to change the number of characters.

Finish building the string before taking views, pointers or iterators.
Growth can relocate the characters. Even a view that stays valid keeps
its original length.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [15. Arrays and spans](./15-arrays-and-spans.md) ·
[Contents](./README.md#contents) ·
[17. Enumerations](./17-enumerations.md) →
