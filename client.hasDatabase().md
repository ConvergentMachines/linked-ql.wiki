Check if a database exists.

## Syntax

```ts
client.hasDatabase(
    name: string,
): Promise<boolean>;
```

| Param    | Description   |
| :------- | :------------ |
| `name`   | A database name. |

## Return Value

+ A boolean indicating whether exists or not

## Usage

Check if database exists:

```js
const exists = await client.hasDatabase('database_1');
```
