<a id='top'></a>

## Files and filesystem

A `std::filesystem::path` <sup>C++17</sup> describes a location. Building
a path requires no file access. File streams <sup>C++98</sup> read and
write the contents.

### Working with paths

Include `<filesystem>` and use `namespace fs = std::filesystem;`.
For `auto path = fs::path{"data"} / "values.csv";` the components are
available separately.

| Expression | Result or effect |
|---|---|
| `path.parent_path()` | `data` |
| `path.filename()` | `values.csv` |
| `path.stem()` | `values` |
| `path.extension()` | `.csv` |
| `path.is_relative()` | `true` |
| `path.lexically_normal()` | Simplify the path without filesystem access. |
| `fs::canonical(path)` | Resolve an existing path and symbolic links. |

`/` joins components using platform rules. An absolute right operand can
replace the left side. A relative path starts at the process's current
working directory.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading a file one line at a time

Save this program as `source_lines.cpp` and run it from the same directory.

```cpp
#include <cstddef>
#include <filesystem>
#include <fstream>
#include <print>
#include <string>

int main()
{
    const std::filesystem::path source{"source_lines.cpp"};
    std::ifstream input{source};
    if (!input) {
        std::println("Open failed");
        return 1;
    }

    std::size_t includes{};
    std::string line;
    while (std::getline(input, line)) {
        if (line.starts_with("#include")) {
            ++includes;
        }
    }
    if (input.bad() || !input.eof()) {
        std::println("Read failed");
        return 1;
    }
    std::println("{} headers", includes); // => 5 headers
}
```

`starts_with` <sup>C++20</sup> tests the line's prefix. The loop reuses
one string whose capacity can grow to fit the longest line. It also
processes a final line without a newline.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Opening and closing files

`std::ofstream out{path, std::ios::noreplace};` <sup>C++23</sup> requests
exclusive creation. Opening fails if the file already exists.

| Mode | Effect |
|---|---|
| Default `std::ofstream` | Create or truncate. |
| `std::ios::app` | Move to the end before every write. |
| `std::ios::ate` | Move to the end once after opening. |
| `std::ios::binary` | Disable platform-specific text translations. |

Combine flags with `|`. The `ate` flag alone does not prevent truncation.
Check `if (!out)` after opening. Destruction closes the stream through
[RAII](./27-memory-management-and-raii.md). When the last write matters,
call `out.close()` and check the stream again to catch buffered errors.
A successful close alone cannot guarantee persistence after power loss.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Directory queries and errors

- `fs::directory_iterator{dir}` visits entries in unspecified order.
  Collect and sort paths if the output needs a stable order.
- `fs::create_directories(dir)` creates missing directories. A `false`
  result can mean that the directory already existed.
- `fs::file_size(path)` can throw `fs::filesystem_error`. With a local
  `std::error_code ec;`, check `ec` after `fs::file_size(path, ec)`
  before using the size.

Open a file directly and check the result. An earlier `exists` query
adds work and the file can change between calls.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [44. Input, output and formatting](./44-input-output-and-formatting.md) ·
[Contents](./README.md#contents) ·
[46. Preprocessor and headers](./46-preprocessor-and-headers.md) →
