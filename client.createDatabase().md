> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Client API](Client-API)*

-------------------

Programmatically perform a `CREATE DATABASE` operation.

> *See related ➞ [CREATE DATABASE](CREATE-DATABASE)*

## Syntax

```ts
client.createDatabase(
    createSpec: string | DatabaseSchemaJson,
    options?: CreateOptions
): Promise<CreateDatabaseResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `createSpec` | [`DatabaseSchemaJson`](schema.json#-database) | A database name, or an object specifying the intended database structure to create. |
| `options?` | [`CreateOptions`](#-createoptions) | Optional extra parameters for the query. |

### └ *`CreateOptions`*

```ts
type CreateOptions = {
    ifNotExists?: boolean;
} & QueryOptions;
```

| Param    | Interfaces | Description   |
| :------- | :------------ | :------------ |
| `ifNotExists?` | - | An optional flag that adds an `EXISTS` check to the operation. Defaults to false. |

| Interface | Description   |
| :------------ | :------------ |
| [QueryOptions](client.query()#-queryoptions) | Inherited options. |

### └ *`CreateDatabaseResult`*

```ts
type CreateDatabaseResult = Database | DatabaseSchema | Savepoint | null;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `Database` | [`Database`](Database-API) | For a `CREATE` operation without a `RETURNING` clause—an instance of `Database` on the just created object. |
| `DatabaseSchema` | [`DatabaseSchema`]() | For an operation with a `RETURNING` clause set to `SCHEMA`-the resulting database schema instance. |
| `Savepoint \| null` | [`Savepoint`](Savepoint-API) | For an operation with a `RETURNING` clause set to `SAVEPOINT`-the `Savepoint` instance associated with the DDL operation; `null` when savepoint creation [has been disabled](Automatic-Schema-Versioning#disabling-auto-savepoints) at the server level. |

## Usage

*See examples ➞ [CREATE DATABASE](CREATE-DATABASE)*

### Call patterns

Specify database by name:

```js
const database = await client.createDatabase(
    'database_1',
    { desc: 'Create description' }
);
```

or by a schema object, optionally specifying a list of tables to create along with the database. (With each listed table corresponding to `TableSchema` *(in [schema.json](schema.json#-table))*.):

```js
const database = await client.createDatabase(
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
    { desc: 'Create description' }
);
```
