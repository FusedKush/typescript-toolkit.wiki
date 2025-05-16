# [`arrays`](../tree/main/toolkit/arrays)
Utility tools for working with [Dynamic-Length Arrays](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).

- [`ArrayifyType`](#arrayifytype)
- [`arrayify()`](#arrayify-1)

<br>

## [`arrayify`](../tree/main/toolkit/arrays/arrayify)
### ArrayifyType
```ts
type ArrayifyType <T> = any[];
```

Convert the specified type into an array, if it is not one already.

#### Template Parameters
- `T`: The type being arrayified.

#### Returns
The arrayified type of `T`.

<br>

### arrayify
```ts
arrayify <T> ( x: T ): ArrayifyType<T>;
// arrayify ( x: unknown ): any[];
```

Convert the specified value into an array, if it is not one already.

#### Template Parameters
- `T`: The type of the value being arrayified.

#### Parameters
- `x`: The value being arrayified.

#### Returns
The [arrayified type](#arrayifytype) of `x`.