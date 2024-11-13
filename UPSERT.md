
> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [LANG](LANG)*

-------------------

The `UPSERT` statement.

> *See APIS ➞ [`client.query()`](client.query()), [`table.upsert()`](table.upsert())*

## Basic Upsert

```js
// (a): SQL syntax
const result = await client.query(
    `UPSERT TABLE public.users
        (name, email)
    VALUES ('Jane', 'jane@example.com')`
);
```

```js
// (b): Object-based syntax
const result = await client.database('public').table('users').upsert(
    { name: 'Jane', email: 'jane@example.com' }
);
```

## Multi-Dimensional Upserts

> *See also ➞ [`Magic Paths`](Magic-Paths)*
