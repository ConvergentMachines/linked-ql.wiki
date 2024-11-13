> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *rollback* date. This returns the data and time of last rollback operation ([`savepoint.rollback()`](savepoint.rollback())).

> *See related ➞ [`savepoint.commitDate()`](savepoint.commitDate())*

## Syntax

```ts
savepoint.rollbackDate(): Date;
```

## Usage

```js
// Rollback savepoint
const savepoint = await client.database('database_1').savepoint();
await savepoint.rollback({
    desc: 'Changes no more necessary'
});
```

```js
// When was savepoint rolled back?
const savepoint = await client.database('database_1').savepoint({ lookAhead: true });
console.log(savepoint.rollbackDate()); // 2024-07-17T22:40:56.786Z
```
