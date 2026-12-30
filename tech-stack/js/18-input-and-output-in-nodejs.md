<a id='top'></a>

## Input and output in Node.js

Node.js provides three standard **streams** through `process`. A shell
can redirect each stream independently.

| Stream | Purpose | Example |
|---|---|---|
| `process.stdin` | Read input | `process.stdin.on("data", read)` |
| `process.stdout` | Write results | `console.log("Ready")` |
| `process.stderr` | Report problems | `console.error("Missing input")` |

### Reading chunks

A **chunk** contains the data available in one read. It can hold part
of a line or several lines. Use `setEncoding("utf8")` to receive text.
The decoder keeps incomplete byte sequences between reads.

**`count.mjs`**

```js
process.stdin.setEncoding("utf8");
let count = 0;

process.stdin.on("data", chunk => {
  for (const point of chunk) count++;
});

process.stdin.on("end", () => {
  process.stdout.write(`${count}\n`);
});
```

The `"data"` handler counts [Unicode code points][unicode] across
chunks. The `"end"` event signals end of input, even for an empty
stream. A shell pipe (`|`) passes one command's output to the next.

```sh
printf 'café😀'   | node count.mjs  # 5
printf 'café😀\n' | node count.mjs  # 6
printf ''         | node count.mjs  # 0
```

The emoji occupies four UTF-8 bytes and two UTF-16 code units.
`for...of` visits it once, even if its bytes arrive in separate reads.

[unicode]: ./04-strings-and-regular-expressions.md#unicode-and-length

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading lines

The `node:readline` module assembles chunks into lines and strips
their line endings. With `crlfDelay: Infinity`, a carriage return and
a following newline count as one ending even if they arrive separately.

**`lines.mjs`**

```js
import { createInterface } from "node:readline";

const lines = createInterface({
  input: process.stdin,
  crlfDelay: Infinity
});

let number = 0;
for await (const line of lines) {
  console.log(`${++number}. ${line}`);
}
```

The `for await...of` loop <sup>ES2018</sup> waits for each line.
At end of input (EOF), the last line is delivered even without a
final newline.

```sh
printf 'first\r\nsecond' | node lines.mjs
# 1. first
# 2. second
```

For a callback instead of a loop, register `lines.on("line", callback)`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Writing output

`console.log` and `console.error` add a newline. With `write`, we
supply the exact text, including any line breaks.

```js
process.stdout.write("Result: ");
process.stdout.write("42\n"); // Result: 42
```

If `write` returns `false`, the stream has accepted the chunk but its
buffer is full enough to pause. Wait for the `"drain"` event before
writing more. Sending the same chunk again would duplicate it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [17. Standard built-ins](./17-standard-built-ins.md) ·
[Contents](./README.md#contents)
