# [`types`](../tree/main/toolkit/types)
General-Purpose TypeScript Helper Types.

- [`types/baseTypes`](#basetypes)
  - [`BaseType`](#basetype)
  - [`BaseTypeString`](#basetypestring)
  - [`getBaseType()`](#getbasetype)
  - [`isBaseType()`](#isbasetype)
  - [`assertBaseType()`](#assertBaseType)
- [`types/isAny`](#isany)
  - [`IsAny`](#isany-1)
- [`types/unionToIntersection`](#uniontointersection)
  - [`UnionToIntersection`](#uniontointersection-1)

<br>

## [`baseTypes`](../tree/main/toolkit/types/baseTypes)
### BaseType
```ts
type BaseType <TypeStringT extends BaseTypeString = never> = string | number | bigint | boolean | symbol | object | any[] | ((...args: any[]) => any) | null | undefined;
```
The _Base Types_ from which all types are derived.

These types are a **superset** of the types recognized by the [`typeof` operator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/typeof).

The `string`-based variant of this type is [BaseTypeString](#basetypestring).

#### Template Parameters
- `TypeStringT`: An optional [BaseTypeString](#basetypestring) or union of `BaseTypeString` members used to determine which _Base Types_ should be returned.

If omitted or `never`, a union of all of the _Base Types_ will be returned.

#### Returns
A union of _Base Types_.

If `TypeStringT` contains a [BaseTypeString](#basetypestring) or union of `BaseTypeString` members, a union containing all of the corresponding _Base Types_ will be returned.

If `TypeStringT` is `never` or the entire [BaseTypeString](#basetypestring) union, a union of all of the _Base Types_ will be returned.

<br>

### BaseTypeString
```ts
type BaseTypeString <TypeT extends BaseType = any> = "string" | "number" | "bigint" | "boolean" | "symbol" | "undefined" | "object" | "function" | "null" | "array";
```
The `string` values corresponding to each of the _Base Types_ from which all types are derived.

This is the `string`-based variant of the [BaseType](#basetype) type.

#### Template Parameters
- `TypeT`: An optional [BaseType](#basetype) or union of `BaseType` members used to determine which _Base Types_ should be returned.

If omitted or `any`, a union of all of the Base Type `string` members will be returned.

#### Returns
A union of Base Type `string` members.

If `TypeT` contains a [BaseType](#basetype) or union of `BaseType` members, a union containing all of the corresponding Base Type `string` members will be returned.

If `TypeT` is `never` or the entire [BaseType](#basetype) union, a union of all of the Base Type `string` members will be returned.

<br>

### getBaseType
```ts
function getBaseType <T extends BaseType> ( x: T ): BaseTypeString<T>;
// function getBaseType ( x: BaseType ): BaseTypeString;
```
Get the [BaseType](#basetype) of the given value.

#### Template Parameters
- `T`: The type of the specified value.

#### Function Parameters
- `x`: The value being evaluated.

#### Returns
A [BaseTypeString](#basetypestring) corresponding to the [BaseType](#basetype) of `x`.

<br>

### isBaseType
```ts
function isBaseType <TypesT extends BaseTypeString | BaseTypeString[]> (
    x: BaseType,
    types: TypesT
): x is BaseType<TypesT extends BaseTypeString[] ? TypesT[number] : TypesT>;
// function getBaseType ( x: BaseType, types: BaseTypeString | BaseTypeString[] ): boolean;
```
Check if the given value is of any of the specified [BaseType](#basetype)s.

#### Template Parameters
- `TypesT`: The type of the `types` argument.

#### Function Parameters
- `x`: The value being evaluated.
- `types`: The [BaseTypeString](#basetypestring) or an array of `BaseTypeString`s corresponding to the [BaseType](#basetype)(s) to check for.

#### Returns
`true` if `x` is of the specified [BaseType](#basetype)(s) or `false` if it is not.

<br>

### assertBaseType
```ts
function assertBaseType <TypesT extends BaseTypeString | BaseTypeString[]> (
    x: BaseType,
    types: TypesT
): x is BaseType<TypesT extends BaseTypeString[] ? TypesT[number] : TypesT>;
// function assertBaseType ( x: BaseType, types: BaseTypeString | BaseTypeString[] ): true;
```
Assert the given value is of any of the specified [BaseType](#basetype)s and throw a [TypeError](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/TypeError) if it is not.

#### Template Parameters
- `TypesT`: The type of the `types` argument.

#### Function Parameters
- `x`: The value being evaluated.
- `types`: The [BaseTypeString](#basetypestring) or an array of `BaseTypeString`s corresponding to the [BaseType](#basetype)(s) to check for.

#### Returns
`true` if `x` is of the specified [BaseType](#basetype)(s).

#### Throws
A [TypeError](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/TypeError) if `x` is not of the specified [BaseType](#basetype)(s).

<br>

## [`isAny`](../tree/main/toolkit/types/isAny)
### IsAny
```ts
type IsAny <T> = boolean;
```
Determine if the given type is `any`.

#### Template Parameters
- `T`: The type being evaluated.

#### Returns
`true` if `T` is `any` and `false` otherwise.

<br>

## [`unionToIntersection`](../tree/main/toolkit/types/unionToIntersection)
### UnionToIntersection
```ts
type UnionToIntersection <U> = any;
```
Transform the specified [union](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types) into an [intersection](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types).

#### Template Parameters
- `U`: The union being transformed into an intersection.

#### Returns
An intersection of the union members of `U`.

If `U` is not a union or is a generic type such as `any`, returns `U`.

If the intersection of the union members of `U` produces an impossible combination (e.g., `true & false`), returns `never`.