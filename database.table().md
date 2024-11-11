> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Obtain a `Table` instance.

## Syntax

```ts
database.table(name): Table;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `name`   | - | A table name. |

| Interface | Description   |
| :------------ | :------------ |
| [Table](Table-API) | The requested `Table` instance. |

## Usage

Obtain a `Table` instance:

```js
const table = database.table('table_1');
```
