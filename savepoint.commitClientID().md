> *[DOCS](Home) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's *commit* reference. This returns the identifier ([`ClientOptions.clientID`](Client-API#-clientoptions)) associated with the Linked QL client that created the savepoint, or if having been rolled back and recommitted, the identifier assocaited with the Linked QL client of last recommit operation ([`savepoint.recommit()`](savepoint.recommit())).

> *See related ➞ [`savepoint.rollbackClientID()`](savepoint.rollbackClientID())*

## Syntax

```ts
savepoint.commitClientID(): string;
```

## Usage

```js
// Who committed savepoint?
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.commitClientID()); // 'johndoe@example.com'
```
