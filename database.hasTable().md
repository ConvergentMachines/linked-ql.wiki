Check if a table exists.

## Syntax

```ts
database.hasTable(
    name: string,
): Promise<boolean>;
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `name` | `string` | A table name. |

## Return Value

+ `boolean`: A boolean indicating whether exists or not

## Usage

Check if table exists:

```js
const exists = await database.hasTable('table_1');
```
