<a id="readme-top"></a>

## Asynchronous code

When an operation finishes later, we can give it a *callback* to run
or use a **promise** <sup>ES6</sup> to work with its result. While we wait, JavaScript
can run other code.

### Which runs first?

A timer with a delay of zero still runs last in this example.

Both callbacks are arrow functions <sup>ES6</sup>. We schedule
the first with the host's `setTimeout()` and the second with
`Promise.resolve().then()` <sup>ES6</sup>.

```javascript
console.log("Start");
setTimeout(() => console.log("Timer"), 0);
Promise.resolve().then(() => console.log("Promise"));
console.log("End");

// Start, End, Promise, Timer
```

1. The current code runs to completion, printing `Start` and `End`.
2. The promise is already fulfilled. Its `then` callback runs as a
   *microtask* once the current code finishes.
3. The event loop can now run the timer callback. A delay of `0`
   schedules it for a later turn.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Promises

A promise starts **pending**. It can settle only once, either
**fulfilled** with a value or **rejected** with a reason.

Suppose we need to check the stock of an item. Here we use a timer
to simulate a lookup that takes time. The remaining examples use
this function.

```javascript
const stock = new Map([["tea", 4], ["coffee", 2]]);

function getStock(item) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (stock.has(item)) {
        resolve(stock.get(item));
      } else {
        reject(new Error("Unknown item"));
      }
    }, 0);
  });
}
```

The `Promise` constructor immediately calls the function we pass it.
Here that function sets a timer. The timer's callback supplies the
result later.

#### Chaining

Each call to `then()` or `catch()` <sup>ES6</sup> returns a **new promise**.
The same holds for `finally()` <sup>ES2018</sup>.
If each box of tea costs $3, what is the total value of our stock?

```javascript
getStock("tea")
  .then(count => count * 3)
  .then(total => console.log(total))         // 12
  .catch(error => console.error(error.message))
  .finally(() => console.log("Done"));       // "Done"
```

- `then()` passes the fulfilled value to the callback. If the callback
  returns a promise, the next step waits for it.
- `catch()` handles a rejection or an error thrown earlier in the chain.
  Returning a fallback value lets the chain continue with that value.
- `finally()` runs in either case. It preserves the outcome unless
  the callback throws or returns a promise that rejects.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### `async` and `await`

Calling an `async` function <sup>ES2017</sup> **always returns a promise**.
When the function reaches `await` <sup>ES2017</sup>, it pauses and
the caller can continue.
Even an already fulfilled promise resumes the function in a later
microtask. On resuming, `await` gives us the fulfilled value or throws the
rejection reason.

Run the examples below in a [module](./11-modules.md). They use
top-level `await` <sup>ES2022</sup> outside the function.

```javascript
async function report(item) {
  try {
    const count = await getStock(item);
    return `${item} has ${count} units left`;
  } catch (error) {
    return error.message;
  }
}

console.log(await report("tea"));  // "tea has 4 units left"
console.log(await report("milk")); // "Unknown item"
```

Here `catch` returns a message, so both calls fulfill. An uncaught
error would reject the promise.

<details>
<summary><strong>Under the hood</strong> · Can removing <code>await</code> change which function catches an error?</summary>

Yes. Try replacing the entire body of `report`'s `try` block with
one of these lines.

- `return getStock(item);` leaves the `try` block as soon as
  `getStock` returns a promise. A later rejection reaches the caller.
- `return await getStock(item);` pauses inside `try`. If the promise
  rejects, execution resumes by throwing at the `await`, where the
  local `catch` can handle it.

With `"milk"`, the first version rejects the promise returned by
`report`. The second fulfills it with the message `"Unknown item"`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### One at a time or together?

Use `await` inside a `for...of` loop when each operation must finish
before the next one starts. For independent lookups, we can start
both before waiting for the results.

```javascript
const items = ["tea", "coffee"];
const lookups = items.map(getStock);
const counts = await Promise.all(lookups);

console.log(counts); // [4, 2]
```

The calls to `getStock` start the work. `Promise.all()` keeps the
results in **input order**, even if the coffee lookup finishes first.

| What do we need? | Method | What happens on rejection? |
|---|---|---|
| All values | `Promise.all()` <sup>ES6</sup> | The first rejection rejects the group. |
| Every outcome | `Promise.allSettled()` <sup>ES2020</sup> | Each result has a `status` and either a `value` or a `reason`. |
| First success | `Promise.any()` <sup>ES2021</sup> | If all reject, we get an `AggregateError` <sup>ES2021</sup>. |
| First outcome | `Promise.race()` <sup>ES6</sup> | If the first outcome is a rejection, the group rejects. |

Settling the group early leaves the other operations running.

**Why did my loop finish early?** `forEach()` ignores the promises
returned by an `async` callback. Use one of the two approaches above.
If the **items themselves arrive over time**, use `for await...of` <sup>ES2018</sup>
as in [reading lines](./12-input-and-output.md#reading-lines).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Errors](./9-errors.md) · [Contents](./README.md#contents) · [11. Modules](./11-modules.md) →
