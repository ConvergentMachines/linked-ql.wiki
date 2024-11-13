> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *commit* PID reference. This returns the process ID/connection ID of the client that performed the original DDL operation, or if having been rolled back and recommitted, the client that performed last recommit operation ([`savepoint.recommit()`](savepoint.recommit())).

> *See related ➞ [`savepoint.rollbackPID()`](savepoint.rollbackPID())*

## Syntax

```ts
savepoint.commitPID(): string;
```

## Usage

```js
// Which client rolled back savepoint?
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.commitPID()); // '72776'
```
