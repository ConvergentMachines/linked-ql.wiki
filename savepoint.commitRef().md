> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *commit* reference. This returns the reference originally passed along with the DDL operation that created the savepoint, or if having been rolled back and recommitted, the reference passed along with last recommit operation ([`savepoint.recommit()`](savepoint.recommit())).

> *See related ➞ [`savepoint.rollbackRef()`](savepoint.rollbackRef())*

## Syntax

```ts
savepoint.commitRef(): string;
```

## Usage

```js
// Who committed savepoint?
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.commitRef()); // 'johndoe@example.com'
```
