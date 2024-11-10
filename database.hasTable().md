Check if a table exists.

## Syntax

```ts
database.hasTable(
    name: string,
): Promise<boolean>;
```

| Param    | Description   |
| :------- | :------------ |
| `name`   | A table name. |

## Return Value

+ A boolean indicating whether exists or not

## Usage

Check if table exists:

```js
const exists = await database.hasTable('table_1');
```
