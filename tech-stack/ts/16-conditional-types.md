<a id='top'></a>

## Conditional types

### Testing assignability

A **conditional type** <sup>TS 2.8</sup> selects a type based on a
relationship between types. In `T extends U ? A : B`, the result is
`A` if `T` is assignable to `U` and `B` otherwise.

```ts
type IdOf<T> = T extends { id: unknown } ? T["id"] : never;

type NumericId = IdOf<{ id: number }>; // number
type Missing = IdOf<{ name: string }>; // never
```

In the true branch, TypeScript knows that `T` has an `id` property.
The [indexed access](./14-type-operators.md#keys-and-indexed-access)
`T["id"]` retrieves its type. The false branch handles inputs without
a required `id`.

A [generic constraint](./13-generics.md#constraints) such as
`T extends { id: unknown }` on the type parameter would reject
`{ name: string }` at the point of use.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Inferring a type from a pattern

`infer` <sup>TS 2.8</sup> names part of the type that matches the
pattern after `extends`. The name is available in the true branch.

```ts
type Unpack<T> = T extends readonly (infer Item)[] ? Item : T;

type Element = Unpack<number[]>;          // number
type Axis = Unpack<readonly ["x", "y"]>;  // "x" | "y"
type Nested = Unpack<string[][]>;         // string[]
type Scalar = Unpack<boolean>;            // boolean
```

The `readonly` array pattern matches both mutable and readonly arrays,
including tuples. It removes one level of nesting. If the pattern
fails, the original type passes through.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Distribution over unions

When the checked type is a type parameter on its own, the conditional
applies to each union member separately. TypeScript combines the
results into a union. This is **distribution**.

```ts
type IsText<T> = T extends string ? true : false;
type AllText<T> = [T] extends [string] ? true : false;

type Each = IsText<string | number>;   // true | false, or boolean
type Whole = AllText<string | number>; // false
```

`string` passes the first test and `number` fails it. Wrapping both
sides in one-element tuples tests the entire union at once.

Returning `never` for rejected members filters a union because `never`
contributes no values to the result.

```ts
type KeepText<T> = T extends string ? T : never;
type Text = KeepText<"x" | 1 | "y">; // "x" | "y"

type IsNever<T> = [T] extends [never] ? true : false;
type Empty = IsNever<never>;         // true
```

A distributive test with `never` has no members to process and produces
`never`. The tuple wrapper lets `IsNever` produce a boolean instead.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [15. Mapped and template literal types][previous] ·
[Contents](./README.md#contents) ·
[17. Utility types](./17-utility-types.md) →

[previous]: ./15-mapped-and-template-literal-types.md
