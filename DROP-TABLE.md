> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [LANG](LANG) • [DDL](DDL) • [Drop](DROP) • [Drop Table](DROP-TABLE)*

-------------------

> *See also ➞ ALTER DATABASE ➞ [`Manage Tables`](ALTER-DATABASE#Manage-Tables)*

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

> [!NOTE]
> 
> While the default function-based syntax may read "drop table", you can imply the "view" kind by setting `options.kind === 'view'`:
> ```js
> client.dropTable(..., { desc: 'Drop description', kind: 'view' });
> ```

Drop with an `IF EXISTS` check:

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

Drop with a `CASCADE` or `RESTRICT` rule *(PostgreSQL)*:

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
