> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [LANG](LANG) • [DROP](DROP)*

-------------------

> *See APIS ➞ [`client.query()`](client.query()), [`client.dropDatabase()`](client.dropDatabase())*

Drop database:

```js
// (a): SQL syntax
await client.query(
    `DROP SCHEMA database_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
await client.dropDatabase(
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

## The `IF EXISTS` clause

Drop with an `EXISTS` check:

```js
// (a): SQL syntax
await client.query(
    `DROP SCHEMA IF EXISTS database_1`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
await client.dropDatabase(
    'database_1',
    { desc: 'Drop description', ifExists: true }
);
```

## The `CASCADE|RESTRICT` clause

Drop with a `CASCADE` or `RESTRICT` rule *(PostgreSQL)*:

```js
// (a): SQL syntax
await client.query(
    `DROP SCHEMA database_1 CASCADE`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
await client.dropDatabase(
    'database_1',
    { desc: 'Drop description', cascade: true }
);
```

### The `RETURNING` clause

Return the dropped database schema:

```js
// (a): SQL syntax
const schema = await client.query(
    `DROP SCHEMA database_1
    RETURNING SCHEMA`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const schema = await client.dropDatabase(
    'database_1',
    { desc: 'Drop description', returning: 'schema' }
);
```

> *See related ➞ [`database.schema()`](database.schema())*

Return the associated savepoint instance:

```js
// (a): SQL syntax
const savepoint = await client.query(
    `DROP SCHEMA database_1
    RETURNING SAVEPOINT`,
    { desc: 'Drop description' }
);
```

```js
// (b): Function-based syntax
const savepoint = await client.dropDatabase(
    'database_1',
    { desc: 'Drop description', returning: 'savepoint' }
);
```

> *See related ➞ [`database.savepoint()`](database.savepoint())*