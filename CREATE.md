
# CREATE

## Lang

```js
const savepoint = await client.query(
    `CREATE DATABASE  database_1`
);
```


## `client.createDatabase()`:

Dynamically run a <code>CREATE DATABASE</code> operation.
<pre><code>client.createDatabase(databaseNameOrJson: string | DatabaseSchemaSpec, options?: Options): Promise&lt;Savepoint&gt;</code></pre>

### Spec

+ `databaseNameOrJson` (string | [`DatabaseSchemaSpec`](https://github.com/linked-db/linked-ql#schemajson)): the database name, or an object specifying the intended database structure to create.
+ `options` (Options, *optional*): as described in [`query()`](#clientquery).
+ Return value: a [`Savepoint`](#the-savepoint-api) instance.

### Usage

Specify database by name:

```js
const savepoint = await client.createDatabase(
    'database_1',
    { desc: 'Just testing database creation' }
);
```

or by a schema object, with an optional list of tables to be created along with it. (Each listed table corresponding to `TableSchemaSpec` *(in [schema.json](https://github.com/linked-db/linked-ql#schemajson))*.):

```js
const savepoint = await client.createDatabase(
    {
        name: 'database_1',
        tables: [{
            name: 'table_1'
            columns: [{ name: 'column_1', type: 'int' }, { name: 'column_2', type: 'time' }]
        }]
    },
    { desc: 'Just testing database creation' }
);
```

Some additional parameters via `options`:

+ `ifNotExists` (boolean, *optional*): a flag to conditionally create the database.

    ```js
    const savepoint = await client.createDatabase('database_1', { ifNotExists: true, description: 'Just testing database creation' });
    ```

</details>
