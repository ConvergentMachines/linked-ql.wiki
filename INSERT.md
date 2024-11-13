> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [LANG](LANG)*

-------------------

The `INSERT` statement.

> *See APIS ➞ [`client.query()`](client.query()), [`table.insert()`](table.insert())*

## Basic Insert

```js
// (a): SQL syntax
const result = await client.query(
    `INSERT TABLE public.users
        (name, email)
    VALUES ('Jane', 'jane@example.com')`
);
```

```js
// (b): Object-based syntax
const result = await client.database('public').table('users').insert(
    { name: 'Jane', email: 'jane@example.com' }
);
```

## Multi-Dimensional Inserts

> *See also ➞ [`Magic Paths`](Magic-Paths)*
