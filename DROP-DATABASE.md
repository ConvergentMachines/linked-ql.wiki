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

> Note that while the function-based syntax may read "drop database", the "schema" type is implied by default.

Drop conditionally:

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

Drop with a `CASCADE` or `RESTRICT` rule *(postgres)*:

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
