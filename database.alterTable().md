> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Programmatically perform an `ALTER TABLE` operation.

> *See related ➞ [ALTER TABLE](ALTER-TABLE)*

## Syntax

```ts
database.alterTable(
    alterSpec: string,
    callback: (tableSchema: TableSchema) => void,
    options?: AlterOptions
): Promise<AlterTableResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `alterSpec` | - | A table name. |
| `callback` | [TableSchema](TableSchema-API) | A callback function that recieves the requested schema. This can be async. |
| `options?` | [`AlterOptions`](#-alteroptions) | Optional extra parameters for the query. |

### └ *`AlterOptions`*

```ts
type AlterOptions = {
    cascadeRule?: boolean;
    existsChecks?: boolean;
} & QueryOptions;
```

| Param    | Interfaces | Description   |
| :------- | :------------ | :------------ |
| `cascadeRule` | - | A flag that adds `CASCADE` flags to subtree manipulations. Defaults to false. *(See ➞ ALTER TABLE ➞ [Managing Columns](ALTER-TABLE#manage-columns))* |
| `existsChecks` | - | A flag that adds `EXISTS` checks to subtree manipulations. Defaults to false. *(See ➞ ALTER TABLE ➞ [Managing columns](ALTER-TABLE#manage-columns))* |

| Interface | Description   |
| :------------ | :------------ |
| [QueryOptions](client.query()#-queryoptions) | Inherited options. |

### └ *`AlterTableResult`*

```ts
type AlterTableResult = Table | TableSchema | Savepoint | null;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `Table` | [`Table`](Table-API) | For an `ALTER` operation without a `RETURNING` clause—an instance of `Table` on the just created object. |
| `TableSchema` | [`TableSchema`]() | For an operation with a `RETURNING` clause set to `SCHEMA`-the resulting database schema instance. |
| `Savepoint \| null` | [`Savepoint`](Savepoint-API) | For an operation with a `RETURNING` clause set to `SAVEPOINT`-the `Savepoint` instance associated with the DDL operation; `null` when savepoint creation [has been disabled](Automatic-Schema-Versioning#disabling-auto-savepoints) at the server level. |

## Usage

*See examples ➞ [ALTER TABLE](ALTER-TABLE)*

### Basic call pattern

Change table name:

```js
// Change table name
await database.alterTable(
    'table_1',
    (schema) => {
        schema.name('table_1_new');
    },
    { desc: 'Alter description' }
);
```
