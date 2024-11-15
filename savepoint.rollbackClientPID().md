> *[DOCS](Home) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *rollback* client PID. This returns the process ID/connection ID of the Linked QL client that performed last rollback operation ([`savepoint.rollback()`](savepoint.rollback())).

> *See related ➞ [`savepoint.commitClientPID()`](savepoint.commitClientPID())*

## Syntax

```ts
savepoint.rollbackClientPID(): string;
```

## Usage

```js
// Which client rolled back savepoint?
const savepoint = await client.database('database_1').savepoint({ lookAhead: true });
console.log(savepoint.rollbackClientPID()); // '72776'
```
