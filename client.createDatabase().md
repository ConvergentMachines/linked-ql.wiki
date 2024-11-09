Programmatically perform a `CREATE DATABASE` operation.

## Syntax

```ts
client.createDatabase(
    createSpec: string | DatabaseSchemaJson,
    options?: CreateOptions
): Promise<Savepoint | boolean>;
```

```ts
type CreateOptions {
    [key: string]: any;
} & QueryOptions
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `createSpec` | `string` or `DatabaseSchemaJson` | A database name, or an object specifying the intended database structure to create. |
| `options` | `CreateOptions` | Extra parameters for the query—which extends standard [`QueryOptions`](client.query()#syntax). |

**└ `CreateOptions`**

| Param    | Type          | Applicable to | Description   |
| :------- | :------------ | :------------ | :------------ |
| `ifNotExists` | boolean | A flag to conditionally create the database. |

## Return Value

+ `Savepoint | boolean`: a Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](client.query()#return-value))*

## Usage

Specify database by name:

```js
const savepoint = await client.createDatabase(
    'database_1',
    { desc: 'Just testing database creation' }
);
```

or by a schema object, optionally specifying a list of tables to create along with the database. (With each listed table corresponding to `TableSchemaJson` *(in [schema.json](https://github.com/linked-db/linked-ql#schemajson))*.):

```js
const savepoint = await client.createDatabase(
    {
        name: 'database_1',
        tables: [{
            name: 'table_1'
            columns: [
                { name: 'column_1', type: 'int' }, 
                { name: 'column_2', type: 'time' }
            ]
        }]
    },
    { desc: 'Just testing database creation' }
);
```

Conditionally create using the `options.ifNotExists` parameter:

```js
const savepoint = await client.createDatabase(
    'database_1',
    { desc: 'Just testing database creation', ifNotExists: true }
);
```
