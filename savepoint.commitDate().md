> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *commit* date. This returns the date and time of the DDL operation that created the savepoint, or if having been rolled back and recommitted, the date and time of last recommit operation ([`savepoint.recommit()`](savepoint.recommit())).

> *See related ➞ [`savepoint.rollbackDate()`](savepoint.rollbackDate())*

## Syntax

```ts
savepoint.commitDate(): Date;
```

## Usage

```js
// When was savepoint committed?
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.commitDate()); // 2024-07-17T22:40:56.786Z
```
