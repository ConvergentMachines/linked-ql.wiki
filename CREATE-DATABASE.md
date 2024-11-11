> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [LANG](LANG) • [DDL](DDL) • [CREATE](CREATE) • [CREATE DATABASE](CREATE-DATABASE)*

-------------------

Create empty database:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `CREATE SCHEMA database_1`,
    { desc: 'Create description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.createDatabase(
    `database_1`,
    { desc: 'Create description' }
);
```

> [!NOTE]
> 
> While the function-based syntax may read "create database", the "schema" kind is implied by default. To actually imply the "database" kind, set `options.kind === 'database'`:
> ```js
> client.createDatabase(..., { desc: 'Create description', kind: 'database' });
> ```

Create with an `IF NOT EXISTS` check:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `CREATE SCHEMA IF NOT EXISTS database_1`,
    { desc: 'Create description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.createDatabase(
    `database_1`,
    { desc: 'Create description', ifNotExists: true }
);
```

Create with tables:

```js
// Function-based syntax
const savepoint = await client.createDatabase({
    name: 'database_1',
    tables: [{
        name: 'table_1',
        columns: []
    }, {
        name: 'table_2',
        columns: []
    }]
}, { desc: 'Create description' });
```
