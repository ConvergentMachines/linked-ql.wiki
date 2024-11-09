*Database* is the API for database-level operations. This object is obtained via [`client.database()`](#clientdatabase)

<details><summary>See content</summary>

+ [`database.name`](#databasename)
+ [`database.createTable()`](#databasecreatetable)
+ [`database.alterTable()`](#databasealtertable)
+ [`database.dropTable()`](#databasedroptable)
+ [`database.hasTable()`](#databasehastable)
+ [`database.tables()`](#databasetables)
+ [`database.table()`](#databasetable)
+ [`database.savepoint()`](#databasesavepoint)
+ [`database.schema()`](#databaseschema)

</details>

## `database.name`:

<details><summary>
The name associated with the <i>Database</i> instance.
<pre><code>database.name: (string, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
const database = client.database('test_db');
console.log(database.name); // test_db
```

</details>

## `database.createTable()`:

<details><summary>
Dynamically run a <code>CREATE TABLE</code> operation.
<pre><code>database.createTable(tableJson: TableSchemaSpec, options?: Options): Promise&lt;Savepoint&gt;</code></pre></summary>

⚙️ Spec:

+ `tableJson` ([`TableSchemaSpec`](https://github.com/linked-db/linked-ql#schemajson)): an object specifying the intended table structure to create.
+ `options` (Options, *optional*): as described in [`query()`](#clientquery).
+ Return value: a [`Savepoint`](#the-savepoint-api) instance.

⚽️ Usage:

```js
const savepoint = await database.createTable({
    name: 'table_1'
    columns: [
        { name: 'column_1', type: 'int' }, 
        { name: 'column_2', type: 'time' }
    ]
}, { description: 'Just testing table creation' });
```

Some additional parameters via `options`:

+ `ifNotExists` (boolean, *optional*): a flag to conditionally create the table.

    ```js
    const savepoint = await database.createTable({
        name: 'table_1'
        columns: [ ... ]
    }, { ifNotExists: true, description: 'Just testing table creation' });
    ```

</details>

## `database.alterTable()`:

<details><summary>
Dynamically run an <code>ALTER TABLE</code> operation.
<pre><code>database.alterTable(tableName: string, callback: (tableSchemaApi: TableSchemaAPI) => void, options?: Options): Promise&lt;Savepoint&gt;</code></pre></summary>

⚙️ Spec:

+ `tableName` (string): the table name.
+ `callback` ((tableSchemaApi: [`TableSchemaAPI`](#the-tableschemaapi-api)) => void): a function that is called with the requested table schema. This can be async.
+ `options`  (Options, *optional*): as described in [`query()`](#clientquery).
+ Return value: a [`Savepoint`](#the-savepoint-api) instance.

⚽️ Usage:

```js
const savepoint = await database.alterTable('table_1', tableSchemaApi => {
    tableSchemaApi.name('table_1_new');
    tableSchemaApi.column('column_1').type('int');
    tableSchemaApi.column('column_2').drop();
}, { description: 'Renaming for testing purposes' });
```

</details>

## `database.dropTable()`:

<details><summary>
Dynamically run a <code>DROP TABLE</code> operation.
<pre><code>database.dropTable(tableName: string, options?: Options): Promise&lt;Savepoint&gt;</code></pre></summary>

⚙️ Spec:

+ `tableName` (string): the table name.
+ `options` (Options, *optional*): as described in [`query()`](#clientquery).
+ Return value: a [`Savepoint`](#the-savepoint-api) instance.

⚽️ Usage:

```js
const savepoint = await database.dropTable('table_1', { description: 'Dropping for testing purposes' });
```

Some additional parameters via `options`:

+ `ifExists` (boolean, *optional*): a flag to conditionally drop the table.

    ```js
    const savepoint = await database.dropTable('table_1', { ifExists: true, description: 'Dropping for testing purposes' });
    ```

+ `cascade` (boolean, *optional*): a flag to force-drop the table along with its dependents.

    ```js
    const savepoint = await database.dropTable('table_1', { cascade: true, description: 'Dropping for testing purposes' });
    ```

</details>

## `database.hasTable()`:

<details><summary>
Check if a table exists.
<pre><code>database.hasTable(tableName: string): Promise&lt;Boolean&gt;</code></pre></summary>

⚙️ Spec:

+ `tableName` (string): the table name.
+ Return value: Boolean.

⚽️ Usage:

```js
const exists = await database.hasTable('table_1');
```

</details>

## `database.tables()`:

<details><summary>
Get a list of available tables.
<pre><code>database.tables(): Promise&lt;Array&lt;string&gt;&gt;</code></pre></summary>

⚙️ Spec:

+ Return value: an array of table names.

⚽️ Usage:

```js
const tables = await database.tables();
console.log(tables); // ['table_1', 'table_2', ...]
```

</details>

## `database.table()`:

<details><summary>
Obtain a <code>Table</code> instance.
<pre><code>database.table(tableName: string): Table</code></pre></summary>

⚙️ Spec:

+ `tableName` (string): the table name.
+ Return value: a [`Table`](#the-table-api) instance.

⚽️ Usage:

```js
const table = database.table('table_1');
```

</details>

## `database.savepoint()`:

<details><summary>
Obtain the next available <i>savepoint</i> for given database.
<pre><code>database.savepoint(options?: { direction: string }): Savepoint</code></pre></summary>

⚙️ Spec:

+ `options` ({ direction: string }, *optional*): extra paramters for the method.
+ Return value: a [`Savepoint`](#the-savepoint-api) instance.

⚽️ Usage:

```js
const savepoint = await database.savepoint();
console.log(savepoint.versionTag); // number

await savepoint.rollback(); // true
```

Some additional parameters via `options`:

+ `direction` (string, *optional*): the direction of lookup - either back in time: `backward` (the default), or forward in time: `forward`.

    ```js
    const savepoint = await database.savepoint({ direction: 'forward' });
    console.log(savepoint.versionTag); // number

    await savepoint.rollback(); // true
    ```

</details>

## `database.schema()`:

<details><summary>
Get the schema structure for a database. (From <code>v0.12.0</code>)
<pre><code>database.schema(tableList: string[] = ['*']): Promise&lt;DatabaseSchemaAPI&gt;</code></pre></summary>

⚙️ Spec:

+ `tableList` (string[] = ['*'], *optional*): an optional list of tables to include in the structure. Defaults to all tables.
+ Return value: a [`DatabaseSchemaAPI`](#the-databaseschemaapi-api) instance; the requested schema.

⚽️ Usage:

```js
const schema = await database.schema();
console.log(schema.name());
console.log(schema.tables());
```

</details>
