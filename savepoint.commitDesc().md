> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *commit* description. This returns the description originally passed along with the DDL operation that created the savepoint, or if having been rolled back and recommitted, the description passed along with last recommit operation ([`savepoint.recommit()`](savepoint.recommit())).

> *See related ➞ [`savepoint.rollbackDesc()`](savepoint.rollbackDesc())*

## Syntax

```ts
savepoint.commitDesc(): string;
```

## Usage

```js
// Why was savepoint committed?
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.commitDesc()); // 'Created products table'
```
