> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the Savepoint's database schema snapshot.

## Syntax

```ts
savepoint.schema(): DatabaseSchema;
```

| Interface | Description  |
| :------- | :------------ |
| [`DatabaseSchema`](DatabaseSchema-API) | The schema snapshot of the database. |

## Usage

Given the following operation:

```js
const databaseSchema = {
    name: 'database_1',
    tables: [{
        name: 'table_1',
        columns: []
    }]
};
const savepoint = await client.createDatabase(databaseSchema, { returning: 'savepoint' });
```

Get the database schema snapshot:

```js
console.log(savepoint.schema()); // An object corresponding to databaseSchema
```

```js
const savepoint = await client.database('database_1').savepoint();
await savepoint.schema(); // An object corresponding to databaseSchema
```
