<a id='top'></a>

## Asynchronous code

An asynchronous operation can finish after the function that started
it returns. A [callback](./08-functions.md#callbacks) or a promise
lets us respond when the result is ready.

### Execution order

Browsers and Node.js provide timers. A zero delay schedules the
callback for a later turn of the event loop.

```js
console.log("Start");
setTimeout(() => console.log("Timer"), 0);
Promise.resolve().then(() => console.log("Promise"));
console.log("End");
// Start, End, Promise, Timer
```

The current code runs to completion. The reaction to the fulfilled
promise runs as a **microtask** before the timer callback. A timer's
delay gives no guarantee about its exact execution time.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Promises

A `Promise` <sup>ES6</sup> starts **pending**. It settles once, either
**fulfilled** with a value or **rejected** with a reason.

`new Promise((resolve, reject) => { ... })` calls its executor
immediately. Calling `resolve` with another promise makes the new
promise follow its outcome. It may still be pending.

**Chaining**

```js
Promise.resolve(3)
  .then(n => n * 2)
  .then(n => console.log(n))                 // 6
  .catch(error => console.error(error))
  .finally(() => console.log("Done"));       // Done
```

Each step returns a new promise.

- `then` passes the fulfilled value to its handler. Returning a
  promise makes the next step wait for it. Throwing rejects the next
  promise in the chain.
- `catch` handles a rejection from an earlier step. Returning a
  fallback value lets the chain continue with that value.
- `finally` <sup>ES2018</sup> runs on either outcome. It preserves
  the outcome unless its handler throws or returns a rejected promise.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### `async` and `await`

An `async` function <sup>ES2017</sup> always returns a promise. An
uncaught exception rejects it. At `await`, the function suspends and
the caller can continue. Even an already fulfilled promise resumes
the function in a later microtask.

```js
async function readOrDefault(promise) {
  try {
    return await promise;
  } catch (error) {
    if (error instanceof RangeError) return 0;
    throw error;
  }
}

await readOrDefault(Promise.resolve(7));              // 7
await readOrDefault(Promise.reject(new RangeError())); // 0
```

`return await promise` turns a rejection into a throw inside `try`.
With `return promise`, the function leaves the block before it can
handle that rejection. Outside an async function, top-level `await`
requires a [module](./16-modules.md) <sup>ES2022</sup>.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sequential and concurrent work

Use `await` inside `for...of` when each operation depends on the
previous one. For independent operations, start them together and
choose how to combine their promises.

```js
const tasks = [1, 2, 3].map(async n => n * 2);
const values = await Promise.all(tasks);
console.log(values); // [2, 4, 6]
```

The calls inside `map` start the work. `Promise.all` preserves **input
order** even when operations finish in a different order.

| Method | When the returned promise settles |
|---|---|
| `Promise.all` | All fulfill or one rejects. |
| `Promise.allSettled` <sup>ES2020</sup> | All settle, with each outcome. |
| `Promise.any` <sup>ES2021</sup> | One fulfills or all reject. |
| `Promise.race` | The first input settles, with either outcome. |

`allSettled` gives each result a `status` and either a `value` or a
`reason`. If every input rejects, `any` rejects with an `AggregateError`.
Settling a group early leaves the other operations running.

`forEach` ignores the promises returned by an async callback. Use
`for...of` or `map` with `Promise.all` when completion matters. For
values that arrive over time, use `for await...of` <sup>ES2018</sup>
as in [reading lines](./18-input-and-output-in-nodejs.md#reading-lines).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [14. Errors](./14-errors.md) ·
[Contents](./README.md#contents) ·
[16. Modules](./16-modules.md) →
