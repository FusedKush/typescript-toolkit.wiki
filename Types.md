# [`types`](../tree/toolkit/types)
General-Purpose TypeScript Helper Types.

- [`IsAny<T>`](#isany)
- [`UnionToIntersection<U>`](#uniontointersection)

<br>

## [`isAny`](../tree/toolkit/types/isAny)
```ts
type IsAny <T> = boolean;
```
Determine if the given type is `any`.

### Template Parameters
- `T`: The type being evaluated.

### Returns
`true` if `T` is `any` and `false` otherwise.

<br>

## [`unionToIntersection`](../tree/toolkit/types/unionToIntersection)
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