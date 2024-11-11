> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Check if a table exists.

## Syntax

```ts
database.hasTable(
    name: string,
): Promise<boolean>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `name`   | - | A table name. |

## Usage

Check if table exists:

```js
const exists = await database.hasTable('table_1');
console.log(exists); // true | false
```
