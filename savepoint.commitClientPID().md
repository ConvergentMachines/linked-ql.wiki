> *[DOCS](Home) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *commit* client PID. This returns the process ID/connection ID of the Linked QL client that performed the original DDL operation, or if having been rolled back and recommitted, of the Linked QL client that performed last recommit operation ([`savepoint.recommit()`](savepoint.recommit())).

> *See related ➞ [`savepoint.rollbackClientPID()`](savepoint.rollbackClientPID())*

## Syntax

```ts
savepoint.commitClientPID(): string;
```

## Usage

```js
// Which client rolled back savepoint?
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.commitClientPID()); // '72776'
```
