<a id="readme-top"></a>

## Input and output

The environment running JavaScript supplies its input and output
facilities. In **Node.js**, a *stream* lets us read or write data
a piece at a time.

| What do we want to do? | Standard stream | Example |
|---|---|---|
| Read input | `process.stdin` | `process.stdin.on("data", read)` |
| Write text exactly as given | `process.stdout` | `process.stdout.write("Hi")` |
| Print a result with a newline | `process.stdout` | `console.log("Hi")` |
| Print a diagnostic with a newline | `process.stderr` | `console.error("Missing input")` |

### Reading chunks

A **chunk** is the data available in one read. A chunk may contain
part of a line or several lines. To count
[Unicode code points](./2-data-types.md#the-string-type), we can
process each chunk as it arrives.

Save this program as `count.mjs`.

The example uses `let`, arrow functions, `for...of` and a template
literal <sup>ES6</sup>. Node.js supplies the streams and their events.

```javascript
process.stdin.setEncoding("utf8");
let count = 0;

process.stdin.on("data", chunk => {
  for (const point of chunk) count++;
});

process.stdin.on("end", () => {
  process.stdout.write(`${count}\n`);
});
```

- `setEncoding("utf8")` decodes bytes into strings, even when the bytes
  of a single code point arrive in separate reads.
- Each `"data"` event supplies another chunk. The counter lives outside
  the callback so it keeps the total across chunks.
- The `"end"` event signals **end of input** (EOF) once we have consumed
  all the data. Even an empty stream ends.

In a shell, `|` sends the output of one command to the next command's
standard input.

```shell
printf 'café😀'   | node count.mjs  # 5
printf 'café😀\n' | node count.mjs  # 6
printf ''         | node count.mjs  # 0
```

The emoji counts once. The newline also counts once when present.

<details>
<summary><strong>Under the hood</strong> · What if a chunk ends halfway through an emoji?</summary>

The UTF-8 bytes for `😀` are `F0 9F 98 80`. Suppose the first read
ends with `F0 9F`. Node's [decoder](https://nodejs.org/api/string_decoder.html)
keeps those two bytes until `98 80` arrives. It can then deliver
the complete character.

That same emoji takes **four bytes** in the input, **two UTF-16 code
units** in the [string](./2-data-types.md#the-string-type) and **one
iteration** of `for...of`. This explains why adding `chunk.length`
would give us a different count.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading lines

When each line is a separate record, `node:readline` assembles the
chunks for us. Save this program as `lines.mjs`.

```javascript
import { createInterface } from "node:readline";

const lines = createInterface({
  input: process.stdin,
  crlfDelay: Infinity
});

let number = 0;
for await (const line of lines) {
  number++;
  console.log(`${number}. ${line}`);
}
```

The `import` declaration <sup>ES6</sup> loads Node's `readline` module.
The `for await...of` loop <sup>ES2018</sup> waits for each complete line.
Here the loop also relies on top-level `await` <sup>ES2022</sup>.

We get the text without its line ending. Setting `crlfDelay` to
`Infinity` treats `\r\n` as one line ending even if the two characters
arrive separately.

```shell
printf 'tea\r\ncoffee' | node lines.mjs
# 1. tea
# 2. coffee
```

The last line arrives at EOF even without a trailing newline.
For a callback that handles each line as it arrives, we can also use
`lines.on("line", callback)` in place of the loop.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing output

Use `console.log()` for complete lines. With `write()`, we supply
the line break ourselves, here inside a template literal <sup>ES6</sup>.

```javascript
const price = 2.5;
process.stdout.write("$");
process.stdout.write(`${price.toFixed(2)}\n`); // $2.50
```

**What if we write faster than the output can handle?** When
`write()` returns `false`, the stream has accepted that chunk.
Wait for its `"drain"` event before writing more.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Modules](./11-modules.md) · [Contents](./README.md#contents) · [13. Common built-ins](./13-built-ins.md) →
