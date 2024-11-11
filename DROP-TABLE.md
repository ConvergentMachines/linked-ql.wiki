Drop table:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP TABLE database_1.table_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description' }
);
```

Drop conditionally:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP TABLE IF EXISTS database_1.table_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description', ifExists: true }
);
```

Drop with a `CASCADE` or `RESTRICT` rule *(postgres)*:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP TABLE database_1.table_1 CASCADE`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.database('database_1').dropTable(
    'table_1',
    { desc: 'Drop description', cascade: true }
);
```
