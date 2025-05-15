# [`types`](../tree/toolkit/types)
General-Purpose TypeScript Helper Types.

- [`IsAny`](#isany)
- [`UnionToIntersection`](#uniontointersection)

<br>

## [`baseTypes`](..tree/main/toolkit/types/baseTypes)
```ts
type BaseType <TypeStringT extends BaseTypeString = never> = string | number | bigint | boolean | symbol | object | any[] | ((...args: any[]) => any) | null | undefined;
```
The _Base Types_ from which all types are derived.

These types are a **superset** of the types recognized by the [`typeof` operator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/typeof).

The `string`-based variant of this type is `BaseTypeString`.

### Template Parameters
- `TypeStringT`: An optional `BaseTypeString` or union of `BaseTypeString` members used to determine which _Base Types_ should be returned.

If omitted or `never`, a union of all of the _Base Types_ will be returned.

### Returns
A union of _Base Types_.

If `TypeStringT` contains a `BaseTypeString` or union of `BaseTypeString` members, a union containing all of the corresponding _Base Types_ will be returned.

If `TypeStringT` is `never` or the entire `BaseTypeString` union, a union of all of the _Base Types_ will be returned.

<br>

```ts
type BaseTypeString <TypeT extends BaseType = any> = "string" | "number" | "bigint" | "boolean" | "symbol" | "undefined" | "object" | "function" | "null" | "array";
```

<br>

## [`isAny`](../tree/main/toolkit/types/isAny)
```ts
type IsAny <T> = boolean;
```
Determine if the given type is `any`.

### Template Parameters
- `T`: The type being evaluated.

### Returns
`true` if `T` is `any` and `false` otherwise.

<br>

## [`unionToIntersection`](../tree/main/toolkit/types/unionToIntersection)
```ts
type UnionToIntersection <U> = any;
```
Transform the specified [union](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types) into an [intersection](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types).

### Template Parameters
- `U`: The union being transformed into an intersection.

### Returns
An intersection of the union members of `U`.

If `U` is not a union or is a generic type such as `any`, returns `U`.

If the intersection of the union members of `U` produces an impossible combination (e.g., `true & false`), returns `never`.