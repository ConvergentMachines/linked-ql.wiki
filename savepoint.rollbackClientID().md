> *[DOCS](Home) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *rollback* client ID. This returns the identifier ([`ClientOptions.clientID`](Client-API#-clientoptions)) associated with the Linked QL client of last rollback operation ([`savepoint.rollback()`](savepoint.rollback())).

> *See related ➞ [`savepoint.commitClientID()`](savepoint.commitClientID())*

## Syntax

```ts
savepoint.rollbackClientID(): string;
```

## Usage

```js
// Rollback savepoint
const savepoint = await client.database('database_1').savepoint();
await savepoint.rollback({
    desc: 'Changes no more necessary',
});
```

```js
// Who rolled back savepoint?
const savepoint = await client.database('database_1').savepoint({ lookAhead: true });
console.log(savepoint.rollbackClientID()); // 'johndoe@example.com'
```
