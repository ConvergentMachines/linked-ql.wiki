> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Programmatically perform a `DROP TABLE` operation.

> *See related ➞ [DROP TABLE](DROP-TABLE)*

## Syntax

```ts
database.dropTable(
    name: string,
    options?: DropOptions
): Promise<DropTableResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `name` | - | An existing table name. |
| `options?` | [`DropOptions`](#-dropoptions) | Optional extra parameters for the query. |

### └ *`DropOptions`*

```ts
type DropOptions = {
    ifExists?: boolean;
    cascade?: boolean;
    restrict?: boolean;
} & QueryOptions;
```

| Param    | Interfaces | Description   |
| :------- | :------------ | :------------ |
| `ifExists?` | - | An optional flag that adds an `EXISTS` check to the operation. Defaults to false. |
| `cascade?` | - | *(PostgreSQL)* An optional flag that adds a `CASCADE` clause to the operation. Defaults to false. |
| `restrict?` | - | *(PostgreSQL)* An optional flag that adds a `RESTRICT` clause to the operation. Defaults to false. |

| Interface | Description   |
| :------------ | :------------ |
| [QueryOptions](client.query()#-queryoptions) | Inherited options. |

### └ *`DropTableResult`*

```ts
type DropTableResult = boolean | TableSchema | Savepoint | null;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
 `boolean` | - | The boolean `true`—the default result type for DDL operations without a `RETURNING` clause. |
| `TableSchema` | [`TableSchema`]() | For an operation with a `RETURNING` clause set to `SCHEMA`-the resulting database schema instance. |
| `Savepoint \| null` | [`Savepoint`](Savepoint-API) | For an operation with a `RETURNING` clause set to `SAVEPOINT`-the `Savepoint` instance associated with the DDL operation; `null` when savepoint creation [has been disabled](Automatic-Schema-Versioning#disabling-auto-savepoints) at the server level. |

## Usage

*See examples ➞ [DROP TABLE](DROP-TABLE)*

### Basic call pattern

Drop a table:

```js
await database.dropTable(
    'table_1',
    { desc: 'Drop description' }
);
```
