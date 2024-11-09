Obtain a `Database` instance.

## Syntax

```ts
client.database(): Database;
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `name` | `string` | A database name. |

## Return Value

+ `Database` : The requested `Database` instance

## Usage

A `Database` instance:

```js
const database = client.database('database_1');
```
