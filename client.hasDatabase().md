> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Client API](Client-API)*

-------------------

Check if a database exists.

## Syntax

```ts
client.hasDatabase(
    name: string,
): Promise<boolean>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `name`   | - | A database name. |

## Usage

Check if database exists:

```js
const exists = await client.hasDatabase('database_1');
console.log(exists); // true | false
```
