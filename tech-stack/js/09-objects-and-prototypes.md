<a id='top'></a>

## Objects and prototypes

An *object* is a collection of properties with its own identity.
Assigning an object to another variable gives both variables access
to the same object.

### Properties and keys

An **object literal** encloses properties in braces. A property key
is a string or a [symbol](./02-data-types.md#symbols). Use a dot for
a fixed name and brackets for an expression that supplies the key.

```js
const point = { x: 1, y: 2 };
const other = point;
const axis = "x";

other[axis] = 3;
point.x;                       // 3
point === other;               // true
point === { x: 3, y: 2 };      // false
String(point);                 // "[object Object]"
Boolean(point);                // true
```

JavaScript converts numeric keys to strings. An **integer index**
uses the usual decimal spelling of an integer from 0 through 2⁵³ − 1.
An **array index** ranges from 0 through 2³² − 2. Strings such as
`"01"` and `"-0"` are ordinary property names.

```js
const values = [];
values["01"] = 7;
values.length; // 0
values[1] = 8;
values["1"];   // 8
values.length; // 2
```

Writing to an array index at or beyond the current
[length](./10-arrays.md#indices-and-length) extends the array to
that index plus one.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Getters and setters

A **data property** stores a value. An **accessor property** runs a
getter on a read, a setter on a write or both, depending on which
functions we define.

```js
const timer = {
  seconds: 90,
  get minutes() { return this.seconds / 60; },
  set minutes(value) { this.seconds = value * 60; },
};

timer.minutes;     // 1.5
timer.minutes = 2;
timer.seconds;     // 120
```

Here `seconds` stores the value. The getter and setter convert
between units without storing a second copy.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Property descriptors

A **descriptor** records how a property behaves. Data descriptors
include `value` and `writable`. Accessor descriptors use `get` and
`set`. Both kinds have `enumerable` and `configurable` attributes.

| Attribute | What does `true` allow? |
|---|---|
| `writable` | Assign a new value to a data property. |
| `enumerable` | Include an own string key in `Object.keys()`. |
| `configurable` | Delete the property or change its definition. |

For a data property created in an object literal, all three flags
start as `true`. When `Object.defineProperty()` creates a new data
property, omitted flags default to `false`.

```js
const point = { x: 1 };
Object.defineProperty(point, "id", { value: 42 });

point.id;                                              // 42
Object.keys(point);                                    // ["x"]
Object.getOwnPropertyDescriptor(point, "id").writable; // false
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Prototype chain

An **own property** belongs directly to an object. If a key is missing,
JavaScript looks for it on the object's prototype, then the next
prototype, until it finds the property or reaches `null`. A property
found on that chain is **inherited**.

```js
const defaults = { size: 10 };
const view = Object.create(defaults);

Object.getPrototypeOf(view) === defaults; // true
"size" in view;                           // true
Object.hasOwn(view, "size");              // false
view.size;                                // 10

view.size = 20;
Object.hasOwn(view, "size");              // true
defaults.size;                            // 10
```

Assigning to the inherited writable data property creates an own
property that **shadows** it. If `size` had an inherited setter,
it would run with `view` as [`this`](./08-functions.md#methods-and-this).
Use `Object.create(null)` for an object with no prototype.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Working with objects

`Object.keys()` returns an object's enumerable own string keys.
`Object.values()` and `Object.entries()` <sup>ES2017</sup> return the
corresponding values and pairs in the same order.

```js
const point = { x: 1, y: 2 };

Object.keys(point);    // ["x", "y"]
Object.values(point);  // [1, 2]
Object.entries(point); // [["x", 1], ["y", 2]]
```

`Object.fromEntries(pairs)` <sup>ES2019</sup> builds an object from
an iterable of key-value pairs, including a
[`Map`](./11-maps-and-sets.md#maps). Use `Reflect.ownKeys()` to list
all own keys, including symbols and non-enumerable properties.

Object spread <sup>ES2018</sup> copies enumerable own string and symbol
properties. Later entries replace earlier ones with the same key.
The copy is **shallow**, so nested objects remain shared.

```js
const source = {
  x: 2,
  get double() { return this.x * 2; },
};
const copy = { ...source, x: 3 };

copy.x;      // 3
copy.double; // 4
source.x;    // 2
```

Spread reads each property once and writes its value as a data
property. Here the getter runs on `source` while `x` is `2`. Changing
`x` in the copy leaves the stored result `4` unchanged.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [08. Functions](./08-functions.md) ·
[Contents](./README.md#contents) ·
[10. Arrays](./10-arrays.md) →
