Programmatically perform an `ALTER DATABASE` operation.

## Syntax

```ts
client.alterDatabase(
    alterSpec: string | { name: string, tables?: string[] },
    callback: (databaseSchema: DatabaseSchemaAPI) => void,
    options?: QueryOptions
): Promise<Savepoint | boolean>;
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `alterSpec` | `string` or `object` | A database name, or an object specifying the name and, optionally, a list of tables to be included in the retrieved database schema instance. |
| `callback` | `function` | A callback function that recieves the requested schema. This can be async. |
| `options` | `QueryOptions` | Standard [`QueryOptions`](client.query()#syntax). |

## Return Value

+ `Savepoint | boolean`: a Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](client.query()#return-value))*

## Usage

Specify database by name:

```js
const savepoint = await client.alterDatabase(
    'database_1',
    (databaseSchema) => {
        databaseSchema.name('database_1_new');
    },
    { desc: 'Renaming for testing purposes' }
);
```

or by an object, with an optional list of tables to be altered along with it:

```js
const savepoint = await client.alterDatabase(
    { name: 'database_1', tables: ['table_1'] },
    (databaseSchema) => {
        databaseSchema.name('database_1_new');
        databaseSchema.table('table_1').column('column_1').name('column_1_new');
        databaseSchema.table('table_1').column('column_2').type('varchar');
    }, 
    { desc: 'Renaming for testing purposes' }
);
```
