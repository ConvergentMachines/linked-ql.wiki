Programmatically perform a `CREATE TABLE` operation.

## Syntax

```ts
database.createTable(
    createSpec: string | TableSchemaJson,
    options?: CreateOptions
): Promise<Savepoint | boolean>;
```

```ts
type CreateOptions {
    [key: string]: any;
} & QueryOptions
```

| Param    | Description   |
| :------- | :------------ |
| `createSpec` | A table name, or an object specifying the intended table structure to create. |
| `options` | Extra parameters for the query—which extends standard [`QueryOptions`](database.query()#syntax). |

**└ `CreateOptions`**

| Param    | Applicable to | Description   |
| :------- | :------------ | :------------ |
| `ifNotExists` | A flag to conditionally create the table. |

## Return Value

+ A Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](database.query()#return-value))*

## Usage

Specify table by name:

```js
const savepoint = await database.createTable(
    'table_1',
    { desc: 'Just testing table creation' }
);
```

or by a schema object, optionally specifying a list of tables to create along with the table. (With each listed table corresponding to `TableSchemaJson` *(in [schema.json](https://github.com/linked-db/linked-ql#schemajson))*.):

```js
const savepoint = await database.createTable(
    {
        name: 'table_1'
        columns: [
            { name: 'column_1', type: 'int' }, 
            { name: 'column_2', type: 'time' }
        ]
    },
    { desc: 'Just testing table creation' }
);
```

Conditionally create using the `options.ifNotExists` parameter:

```js
const savepoint = await database.createTable(
    'table_1',
    { desc: 'Just testing table creation', ifNotExists: true }
);
```
