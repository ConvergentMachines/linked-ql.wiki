> *[DOCS](Home) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's version tag.

> *See related ➞ [`savepoint.versionTags()`](savepoint.versionTags())*

## Syntax

```ts
savepoint.versionTag(): number;
```

## Usage

A database's life starts at version 1:

```js
// Version 1
const savepoint = await client.createDatabase(
    {
        name: 'database_1',
        tables: [{
            name: 'table_1',
            columns: [],
        }]
    },
    { desc: 'Create description', returning: 'savepoint' }
);
console.log(savepoint.versionTag()); // 1
```

Subsequent alterations increment the version:

```js
// Version 2
const savepoint = await client.database('database_1').createTable(
    {
        name: 'table_2',
        columns: [],
    },
    { desc: 'Create description', returning: 'savepoint' }
);
console.log(savepoint.versionTag()); // 2
```

```js
// Version 2 currently
const savepoint = await client.database('database_1').savepoint();
console.log(savepoint.versionTag()); // 2
```
