> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [LANG](LANG) • [DDL](DDL) • [DROP](DROP) • [DROP DATABASE](DROP-DATABASE)*

-------------------

Drop database:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP SCHEMA database_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.dropDatabase(
    'database_1',
    { desc: 'Drop description' }
);
```

> [!NOTE]
> 
> While the function-based syntax may read "drop database", the "schema" kind is implied by default. To actually imply the "database" kind, set `options.kind === 'database'`:
> ```js
> client.dropDatabase(..., { desc: 'Drop description', kind: 'database' });
> ```

Drop with an `IF EXISTS` check:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP SCHEMA IF EXISTS database_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.dropDatabase(
    'database_1',
    { desc: 'Drop description', ifExists: true }
);
```

Drop with a `CASCADE` or `RESTRICT` rule *(PostgreSQL)*:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP SCHEMA database_1 CASCADE`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.dropDatabase(
    'database_1',
    { desc: 'Drop description', cascade: true }
);
```
