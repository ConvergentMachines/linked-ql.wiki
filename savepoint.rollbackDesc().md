> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *rollback* description. This returns the description originally passed along with last rollback operation ([`savepoint.rollback()`](savepoint.rollback())).

> *See related ➞ [`savepoint.commitDesc()`](savepoint.commitDesc())*

## Syntax

```ts
savepoint.rollbackDesc(): string;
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
// Why was savepoint rolled back?
const savepoint = await client.database('database_1').savepoint({ lookAhead: true });
console.log(savepoint.rollbackDesc()); // 'Changes no more necessary'
```
