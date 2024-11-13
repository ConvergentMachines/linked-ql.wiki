> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API)*

-------------------

*Client* is the *base* object for the various top-level clients in Linked QL. Each instance implements the following methods:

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

## Instantiation

Instances of the Linked QL client are created as shown in the [getting started](https://github.com/linked-db/linked-ql/) guide. See [`ClientOptions`](#-clientoptions) below for the list of options shared by most or all clients.

## └ *`ClientOptions`*

```ts
type ClientOptions = {
    // Language options
    dialect?: string;
    ansiQuotes?: boolean;
    // Language extensions
    mysqlReturningClause?: boolean;
    // Schema options
    schemaSelector?: object | object[];
    schemaCacheInvalidation?: number;
    // Savepoints options
    autoSavepoints?: boolean;
    commitRef?: string;
    // Other
    autoBindings?: boolean;
};
```

| Param    | Interfaces | Description   |
| :------- | :------------ | :------------ |
| `schemaCacheInvalidation?` | - | An optional flag that adds `CASCADE` flags to subtree manipulations. Defaults to false. *(See ➞ ALTER DATABASE ➞ [Managing Tables](ALTER-DATABASE#manage-tables))* |
| `schemaCacheInvalidation?` | - | An optional flag that adds `CASCADE` flags to subtree manipulations. Defaults to false. *(See ➞ ALTER DATABASE ➞ [Managing Tables](ALTER-DATABASE#manage-tables))* |
| `existsChecks?` | - | An optional flag that adds `EXISTS` checks to subtree manipulations. Defaults to false. *(See ➞ ALTER DATABASE ➞ [Managing Tables](ALTER-DATABASE#manage-tables))* |
