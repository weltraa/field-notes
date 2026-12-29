<a id="readme-top"></a>

## Files and filesystem

A `std::filesystem::path` describes a location. A file stream gives
us access to its contents. Building a path doesn't open a file or
even require it to exist.

### Working with paths

Use `#include <filesystem>` and a namespace alias such as
`namespace fs = std::filesystem;`. Suppose we have
`const auto report = fs::path{"orders"} / "tea.csv";`.

| Expression | Result or effect |
|---|---|
| `report.parent_path()` | `orders` |
| `report.filename()` | `tea.csv` |
| `report.stem()` | `tea` |
| `report.extension()` | `.csv`, including the dot |
| `report.is_relative()` | `true` |
| `report.lexically_normal()` | Simplify the spelling without reading the filesystem. |
| `fs::canonical(report)` | Resolve an existing path, including symbolic links. |

Use `/` to join path components. It applies the platform's path
rules. An absolute right operand can replace the left side.
Relative paths are resolved from the process's working directory.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a file one line at a time

Save this example under the name below and run it from the same
directory. It reads its own source and counts the include lines.

`source_lines.cpp`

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
        std::println("Could not open {}", source.string());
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

The loop reuses a string. Its capacity can grow to fit long lines,
so memory use depends on the longest line we encounter. We don't
need to load the whole file. A final line without a newline still
gets processed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing without losing data

Include `<fstream>`. Choose the mode before opening the stream.
For example, `std::ofstream out{path, std::ios::noreplace};` asks
to create a new file and fails if it already exists.

| Mode | Effect |
|---|---|
| Default `std::ofstream` | Create a file or truncate an existing one. |
| `std::ios::noreplace` | Open for exclusive creation with an appropriate output mode. |
| `std::ios::app` | Move to the end before every write. |
| `std::ios::ate` | Move to the end once at open time. Other flags still apply. |
| `std::ios::binary` | Disable text translations where the platform distinguishes the two modes. |

Combine flags with `|`, as in `std::ios::app | std::ios::binary`.
Check `if (!out)` after opening. When success depends on the final
write, call `out.close()` and check the stream again.

<details>
<summary><strong>Under the hood</strong> · Why check the result of closing?</summary>

Streams can buffer data. The last write may report success before
the operating system receives those bytes. Destruction closes the
file through [RAII](./23-memory-management-and-raii.md). Closing
explicitly gives us a chance to detect a failure and tell the caller.
A successful close alone doesn't guarantee persistence after power loss.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Directory queries and errors

- `fs::directory_iterator{folder}` visits entries in unspecified
  order. Collect and sort the paths only if the output needs an order.
- `fs::create_directories(folder)` creates missing parent directories.
  A `false` result can mean the directory already existed.
- `fs::file_size(path)` can throw `fs::filesystem_error`. The overload
  `fs::file_size(path, ec)` reports filesystem errors through a local
  `std::error_code ec;`. Check `ec` before using the size.

Each query may require a trip to the operating system. If we need
to open a file, attempt the open and check its result. An earlier
`exists` check adds work and the file can change between the calls.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [38. Input, output and formatting](./38-input-output-and-formatting.md) · [Contents](./README.md#contents) · [40. Preprocessor, headers and modules](./40-preprocessor-headers-and-modules.md) →
