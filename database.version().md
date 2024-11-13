> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Get the database's current version tag.

## Syntax

```ts
database.version(): Promise<number>;
```

## Usage

Get current version tag:

```js
const version = await database.version();
console.log(version); // number
```
