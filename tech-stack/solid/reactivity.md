## Reactivity

Solid does not re-run components. Instead:

1. It runs each component **once**.
2. **Records** which **reactive values** each expression reads.
3. **Re-runs only** those expressions **when** the values they read **change**.

### Signals

A *signal* holds a value and tracks which computations read it. `createSignal` returns a getter and a setter:

```js
import { createSignal } from 'solid-js';

const [quantity, setQuantity] = createSignal(1);
```
#### Updating signals

The setter accepts a value or an updater function.

```js
setQuantity(5);          // Replace
setQuantity(q => q + 1); // Update from previous value
```

>[!NOTE]
> The updater receives the latest value, including pending updates 
> from the same event.

#### Tracking scopes

**Where you read** a **signal determines** whether the code reacts to 
**future changes.**

| Read location | Tracked |
| --- | --- |
| JSX expressions | Yes |
| Memo callbacks | Yes |
| Effect callbacks | Yes |
| Component body | No |
| Inside `untrack` | No |

#### Untracked reads

Use `untrack` to read a reactive value without registering it as a dependency 
of the current tracking scope.

```js
import { untrack } from 'solid-js';

const initialQuantity = untrack(quantity);
```

Use it when:

- You need a snapshot, not a reactive subscription.
- The source does not depend on asynchronous data.

> [!CAUTION]
> Untracked reads of asynchronous data may throw while pending
> or return a previous committed value during a transition.
> Be careful with props, as their source may be asynchronous.

`untrack` silences the untracked-read warning but does not
restore lost reactivity.

**Mental model:** Read, don't subscribe.

#### Writable derived signals

Use a *writable derived signal* when you need local, editable state that resets 
when its reactive source changes.

```js
const [value, setValue] = createSignal(() => props.initial);
```

- Derives its value from a reactive source.
- Allows local overrides through the setter.
- Recomputes when a tracked dependency changes.

Local updates do not modify the source.

> [!NOTE]
> A local override persists until the derived signal
> recomputes. No synchronization effect is needed.

**Mental model:** Follow the source, allow local overrides.

### Derived values

A *derived value* is computed from existing reactive state
rather than stored independently.

#### Plain functions

Prefer plain functions for simple derivations.

```js
const subtotal = () => quantity() * price;
```

- No cached result or independent tracking scope.
- Recomputes on every call.
- Inherits the caller's tracking scope.

#### Memos

`createMemo` creates a read-only, cached reactive value
with its own tracking scope.

```js
import { createMemo } from 'solid-js';

const subtotal = createMemo(() => quantity() * price);
```

Use a memo when:

- A calculation is expensive.
- Multiple readers consume the same derived value.
- Downstream readers should update only when the result changes.

Memos track their dependencies, cache their result,
and perform an equality check before notifying readers.

> [!CAUTION]
> Memo callbacks must not write to signals or stores.
> Return the derived value instead.

> [!NOTE]
> Memos may be async. Pending reads are handled by the
> nearest `Loading` boundary.

**Mental model:** Compute, cache, and notify on change.
