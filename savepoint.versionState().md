> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's version state.

## Syntax

```ts
savepoint.versionState(): string;
```

## Usage

Savepoints are in the `commit` state by default:

```js
// initial creation
const savepoint = await client.createDatabase(
    {
        name: 'database_1',
        tables: [{
            name: 'table_1',
            columns: [],
        }]
    },
    { returning: 'savepoint' }
);
console.log(savepoint.versionState()); // "commit"
```

A rollback sets them to the `rollback` state:

```js
// Rollback to version 0
await savepoint.rollback({
    desc: 'Changes no more necessary'
});
console.log(savepoint.versionState()); // "rollback"
```

```js
// Version 0 currently
const savepoint = await client.database('database_1').savepoint({ lookAhead: true });
console.log(savepoint.versionState()); // "rollback"
```

A recommit (i.e. *rollforward*) sets them back to the `commit` state:

```js
// Rollforward to version 1
await savepoint.recommit({
    desc: 'Changes necessary again'
});
console.log(savepoint.versionState()); // "commit"
```

```js
// Version 1 currently
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.versionState()); // "commit"
```
