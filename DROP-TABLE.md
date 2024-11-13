> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [LANG](LANG) • [Drop](DROP)*

-------------------

> *See APIS ➞ [`client.query()`](client.query()), [`database.dropTable()`](database.dropTable())*

> *See related ➞ ALTER DATABASE ➞ [`Manage Tables`](ALTER-DATABASE#Manage-Tables)*

Drop table:

```js
// (a): SQL syntax
await client.query(
    `DROP TABLE database_1.table_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description' }
);
```

> [!NOTE]
> 
> While the default function-based syntax may read "drop table", you can imply the "view" kind by setting `options.kind === 'view'`:
> ```js
> client.dropTable(..., { desc: 'Drop description', kind: 'view' });
> ```

## The `IF EXISTS` clause

Drop with an `EXISTS` check:

```js
// (a): SQL syntax
await client.query(
    `DROP TABLE IF EXISTS database_1.table_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description', ifExists: true }
);
```

## The `CASCADE|RESTRICT` clause

Drop with a `CASCADE` or `RESTRICT` rule *(PostgreSQL)*:

```js
// (a): SQL syntax
await client.query(
    `DROP TABLE database_1.table_1 CASCADE`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description', cascade: true }
);
```

## The `RETURNING` clause

Return the dropped table schema:

```js
// (a): SQL syntax
const schema = await client.query(
    `DROP TABLE database_1.table_1
    RETURNING SCHEMA`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const schema = await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description', returning: 'schema' }
);
```

> *See related ➞ [`table.schema()`](table.schema())*

Return the associated savepoint instance:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP TABLE database_1.table_1
    RETURNING SAVEPOINT`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description', returning: 'savepoint' }
);
```

> *See related ➞ [`database.savepoint()`](database.savepoint())*