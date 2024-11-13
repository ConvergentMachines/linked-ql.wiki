> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *rollback* reference. This returns the reference originally passed along with last rollback operation ([`savepoint.rollback()`](savepoint.rollback())).

> *See related ➞ [`savepoint.commitRef()`](savepoint.commitRef())*

## Syntax

```ts
savepoint.rollbackRef(): string;
```

## Usage

```js
// Rollback savepoint
const savepoint = await client.database('database_1').savepoint();
await savepoint.rollback({
    desc: 'Changes no more necessary',
    ref: 'johndoe@example.com'
});
```

```js
// Who rolled back savepoint?
const savepoint = await client.database('database_1').savepoint({ lookAhead: true });
console.log(savepoint.rollbackRef()); // 'johndoe@example.com'
```
