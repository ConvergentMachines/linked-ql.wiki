> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API)*

-------------------

*Client* is the top-level interface in Linked QL. Each instance implements the following methods:

| API      | Description   |
| :------- | :------------ |
| [`client.query()`](client.query()) | Run an arbitrary query. |
| [`client.createDatabase()`](client.createDatabase()) | Programmatically perform a `CREATE DATABASE` operation. |
| [`client.renameDatabase()`](client.renameDatabase()) | Programmatically perform a `RENAME DATABASE` operation. |
| [`client.alterDatabase()`](client.alterDatabase()) | Programmatically perform an `ALTER DATABASE` operation. |
| [`client.dropDatabase()`](client.dropDatabase()) | Programmatically perform a `DROP DATABASE` operation. |
| [`client.hasDatabase()`](client.hasDatabase()) | Check if a database exists. |
| [`client.databases()`](client.databases()) | Get the list of databases. |
| [`client.database()`](client.database()) | Obtain a `Database` instance. |
| [`client.schema()`](client.schema()) | Obtain the root schema instance. |
| [`client.listen()`](client.listen()) | Bind an event listener. |
| [`client.getPID()`](client.getPID()) | Get your client connection ID. |

## Usage

Obtain the Linked QL client for your database as shown in the [getting started](https://github.com/linked-db/linked-ql/) guide.
