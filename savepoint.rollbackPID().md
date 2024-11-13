> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *rollback* PID reference. This returns the process ID/connection ID of the client that performed last rollback operation ([`savepoint.rollback()`](savepoint.rollback())).

> *See related ➞ [`savepoint.commitPID()`](savepoint.commitPID())*

## Syntax

```ts
savepoint.rollbackPID(): string;
```

## Usage

```js
// Which client rolled back savepoint?
const savepoint = await client.database('database_1').savepoint({ lookAhead: true });
console.log(savepoint.rollbackPID()); // '72776'
```
