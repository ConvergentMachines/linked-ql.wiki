This is a progressive documentation of the Linked QL API.

## High Level APIs

These are the high-level database abstraction APIs in Linked QL.

| API      | Description   |
| :------- | :------------ |
| [`Client`](Client-API) | The top-level Linked QL API |
| [`Database`](Database-API) | The database-level Linked QL API |
| [`Table`](Table-API) | The table-level Linked QL API |
| [`Savepoint`](Savepoint-API) | The Savepoint API |

Above, the `Client`, `Database`, and `Table` APIs have the following relationship:

```js
Client
    .database(): Database
        .table(): Table
```

These APIs at play could look something like:

```js
// Create database "database_1"
await client.createDatabase(
    'database_1',
    { ifNotExists: true }
);
```

```js
// Enter "database_1" and create a table
await client.database('database_1').createTable({
    name: 'table_1', columns: [
        { name: 'column_1', type: 'int', identity: true, primaryKey: true },
        { name: 'column_2', type: 'varchar' },
        { name: 'column_3', type: 'varchar' },
    ]
});
```

```js
// Enter "table_1" and insert data
await client.database('database_1').table('table_1').insert({
    column_2: 'Column 2 test content',
    column_3: 'Column 3 test content',
});
```

While the primary query API in here is `client.query()`, Linked QL comes with the additional APIs to let you programmatically do the same things possible with `client.query()`.

## DQL APIs

These are the Data Query APIs.

| API      | Description   |
| :------- | :------------ |
| [`SelectStatement`](SelectStatement-API) | The `SelectStatement` API |

*Additional details coming soon.*

## DML APIs

These are the Data Manipulation APIs.

| API      | Description   |
| :------- | :------------ |
| [`InsertStatement`](InsertStatement-API) | The `InsertStatement` API |
| [`UpsertStatement`](UpsertStatement-API) | The `UpsertStatement` API |
| [`UpdateStatement`](UpdateStatement-API) | The `UpdateStatement` API |
| [`DeleteStatement`](DeleteStatement-API) | The `DeleteStatement` API |

*Additional details coming soon.*

## DDL APIs

These are the Data Definition APIs.

| API      | Description   |
| :------- | :------------ |
| [`CreateDatabase`](CreateDatabase-API) | The `CreateDatabase` API |
| [`RenameDatabase`](RenameDatabase-API) | The `RenameDatabase` API |
| [`AlterDatabase`](AlterDatabase-API) | The `AlterDatabase` API |
| [`DropDatabase`](DropDatabase-API) | The `DropDatabase` API |

*Additional details coming soon.*

| API      | Description   |
| :------- | :------------ |
| [`CreateTable`](CreateTable-API) | The `CreateTable` API |
| [`RenameTable`](RenameTable-API) | The `RenameTable` API |
| [`AlterTable`](AlterTable-API) | The `AlterTable` API |
| [`DropTable`](DropTable-API) | The `DropTable` API |

*Additional details coming soon.*
