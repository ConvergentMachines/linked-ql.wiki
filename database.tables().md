> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Get the list of tables.

## Syntax

```ts
database.tables(): Promise<Array<string>>;
```

## Usage

Get the list of tables:

```js
const tables = await database.tables();
console.log(tables); // ['table_1', 'table_2']
```
