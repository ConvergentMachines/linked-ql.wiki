> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API)*

-------------------

*Database* is the API for database-level operations. Each instance implements the following methods:

| API      | Description   |
| :------- | :------------ |
| [`database.createTable()`](database.createTable()) | Programmatically perform a `CREATE TABLE` operation. |
| [`database.renameTable()`](database.renameTable()) | Programmatically perform a `RENAME TABLE` operation. |
| [`database.alterTable()`](database.alterTable()) | Programmatically perform an `ALTER TABLE` operation. |
| [`database.dropTable()`](database.dropTable()) | Programmatically perform a `DROP TABLE` operation. |
| [`database.hasTable()`](database.hasTable()) | Check if a table exists. |
| [`database.tables()`](database.tables()) | Get the list of tables. |
| [`database.table()`](database.table()) | Obtain a `Table` instance. |
| [`database.schema()`](database.schema()) | Obtain the database schema instance. |
| [`database.savepoint()`](database.savepoint()) | Get the database's latest savepoint. |
| [`database.version()`](database.version()) | Get the database's current version tag. |

## Instantiation

Instances of `Database` are obtained via the [`client.database()`](client.database()) and [`client.createDatabase()`](client.createDatabase()) methods.
