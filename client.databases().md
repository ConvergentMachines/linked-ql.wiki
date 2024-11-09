Get the list of databases.

## Syntax

```ts
client.databases(): Promise<Array<string>>;
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `name` | `string` | A database name. |

## Return Value

+ `Array`: An array of database names

## Usage

Available databases:

```js
const databases = await client.databases();
```
