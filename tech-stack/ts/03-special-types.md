<a id='top'></a>

## Special types

| Type | What can we assume? |
|---|---|
| `unknown` <sup>TS 3.0</sup> | Any value may arrive. Check it before use. |
| `any` | The checker allows most operations without proof. |
| `void` | The caller should ignore the return value. |
| `never` <sup>TS 2.0</sup> | No value is possible. |

### `unknown` and `any`

Both accept any input. The difference appears when we use the value.
For example, [`JSON.parse`](../js/17-standard-built-ins.md#json)
returns `any`. Valid JSON can represent a string, number, object or
other value.

```ts
const raw = JSON.parse('"hello"'); // any
const input: unknown = raw;

raw.toUpperCase(); // allowed without a check
// input.toUpperCase(); // Error: input is unknown

if (typeof input === "string") {
  input.toUpperCase(); // "HELLO"
}
```

The `typeof` test [narrows](./09-narrowing.md) `input` to `string`
inside the branch. Assigning `raw` to `unknown` confines the unchecked
value to the point where it enters the program.

An `any` can spread. For example, reading a property of an `any`
typically gives another `any`. A misspelling can go undetected until
the code runs.

Under `strict`, a [caught exception](../js/14-errors.md#handling-an-error)
has type `unknown` by default <sup>TS 4.4</sup>. JavaScript can throw
any value. Check `error instanceof Error` before reading `error.message`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### `void`

A function with an explicit `void` return annotation can finish without
returning a result. Returning a number from its body is an error.

```ts
function print(n: number): void {
  console.log(n);
  // return n; // Error: number is incompatible with void
}
```

A [callback](./11-functions.md#callbacks) typed `() => void` lets its caller
ignore the result. The supplied implementation may return a value.

```ts
const next: () => void = () => 1;
const result = next(); // type void, runtime value 1
// result.toFixed(); // Error: result has type void
```

A return type of `undefined` requires that specific value. A `void`
callback makes no such promise.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### `never`

A function returning `never` cannot complete normally. It may throw
an exception or loop forever.

```ts
function fail(message: string): never {
  throw new Error(message);
}

function requireName(name: string | undefined): string {
  if (name === undefined) fail("Missing name");
  return name; // string
}
```

The failing branch cannot reach the last line. Only `string` remains
there. If control flow rules out every possible value, the remaining
type is `never`. This makes it useful for
[exhaustiveness checks](./09-narrowing.md#exhaustiveness).

Adding `never` to a union introduces no new values, so `string | never`
simplifies to `string`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [02. Types and inference](./02-types-and-inference.md) ·
[Contents](./README.md#contents) ·
[04. Arrays and tuples](./04-arrays-and-tuples.md) →
