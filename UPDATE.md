> *[DOCS](Home) • [LANG](LANG)*

-------------------

The `UPDATE` statement.

> *See APIS ➞ [`client.query()`](client.query()), [`table.update()`](table.update())*

| Section | Description |
| :------ | :---------- |
| [Basic Update](#basic-update) | Run a basic *UPDATE* operation. |
| [The `SET` Clause](#the-set-clause) | - |
| [The `WHERE` Clause](#the-where-clause) | - |
| [The `RETURNING` Clause](#the-returning-clause) | - |
| [Multi-Dimensional Inserts](#multi-dimensional-inserts) | Insert multi-dimensional data structures without doing the rough work. |

## Basic Update

```js
// (a): SQL syntax
const result = await client.query(
    `UPDATE TABLE public.users
    SET name = 'Jane', email = 'jane@example.com'`
);
```

```js
// (b): Object-based syntax
const result = await client.database('public').table('users').update(
    { name: 'Jane', email: 'jane@example.com' }
);
```

## The `WHERE` Clause

Find by simple expression:

```js
// (a): SQL syntax
const result = await client.query(
    `UPDATE TABLE public.users
    SET name = 'Jane', email = 'jane@example.com'
    WHERE name = 'John' AND role = 'guest'`
);
```

```js
// (b): Object-based syntax
const result = await client.database('public').table('users').update(
    { name: 'Jane', email: 'jane@example.com' },
    { where: [
        { eq: ['name', { value: 'John' }] },
        { eq: ['role', { value: 'guest' }] }
    ] }
);
```

```js
// (c): Function-based syntax
const result = await client.database('public').table('users').update(
    { name: 'Jane', email: 'jane@example.com' },
    { where: [
        (q) => q.eq('name', (r) => r.value('John')),
        (q) => q.eq('role', (r) => r.value('guest'))
    ] }
);
```

Find by simple expression:

```js
// (a): SQL syntax
const result = await client.query(
    `UPDATE TABLE public.users
    SET name = 'Jane', email = 'jane@example.com'
    WHERE role IS NOT NULL AND COALESCE(email, phone) IS NOT NULL)`
);
```

```js
// (b): Object-based syntax
const result = await client.database('public').table('users').update(
    { name: 'Jane', email: 'jane@example.com' },
    { where: [
        { isNotNull: 'role' },
        { isNotNull: { fn: ['COALESCE', 'email', 'phone'] } }
    ] }
);
```

```js
// (c): Function-based syntax
const result = await client.database('public').table('users').update(
    { name: 'Jane', email: 'jane@example.com' },
    { where: [
        { isNotNull: 'role' },
        { isNotNull: { fn: ['COALESCE', 'email', 'phone'] } }
    ] }
);
```

Find by complex expression:

```js
// (a): SQL syntax
const result = await client.query(
    `UPDATE TABLE public.users
    SET name = 'Jane', email = 'jane@example.com'
    WHERE (role = $1 OR role = $2) AND (
        email IS NOT NULL OR (
            phone IS NOT NULL AND country_code IS NOT NULL
        )
    )`
);
```

```js
// (b): Object-based syntax
const result = await client.database('public').table('users').update(
    { name: 'Jane', email: 'jane@example.com' },
    { where: [
        { some: [
            { eq: ['role', { binding: 'admin' }] },
            { eq: ['role', { binding: 'contributor' }] }
        ] },
        { some: [
            { isNotNull: 'email' },
            { every: [
                { isNotNull: 'phone' },
                { isNotNull: 'country_code' }
            ] }
        ] }
    ] }
);
```

```js
// (c): Function-based syntax
const result = await client.database('public').table('users').update(
    { name: 'Jane', email: 'jane@example.com' },
    { where: [
        (q) => q.some(
            (r) => r.eq('role', (s) => s.binding('admin')),
            (r) => r.eq('role', (s) => s.binding('contributor')),
        ),
        (q) => q.some(
            (r) => r.isNotNull('email'),
            (r) => r.every(
                (s) => s.isNotNull('phone'),
                (s) => s.isNotNull('country_code')
            )
        )
    ] }
);
```

## Multi-Dimensional Updates

While you could update relational data individually and manually create the relevant associations, Linked QL supports special path operators that let you express relationships graphically. (See ➞ [`Magic Paths`](Magic-Paths).) Or if you want, you could simply pass in your raw multi-dimensional data and Linked QL will do a neat multi-dimensional update for you.

### Example 1:

For each book entry updated, create or update a user, associated as *author*, with the specified email:

```js
// (a): SQL syntax
const result = await client.query(
    `UPDATE public.books
    SET
        title = 'Beauty and the Beast',
        content = '(C) 2024 johndoed@example.com\nBeauty and the Beast...',
        author ~> email = 'johndoed@example.com'
    WHERE id = 1`,
);
```

```js
// (c): Object-based syntax (2)
const result = await client.database('public').table('books').update(
    { title: 'Beauty and the Beast', content: '(C) 2024 johndoed@example.com\nBeauty and the Beast...', author: { email: 'johndoed@example.com' } },
    { where: { eq: ['id', { value: 1 }] }}
);
```

### Example 2:

For each user updated, create or update an associated book entry with the specified title and content, returning entire tree:

```js
const result = await client.query(
    `UPDATE public.users
    SET name = 'John Doe 2025',
        author <~ public.books: (
            title,
            content
        ) = (
            'Beauty and the Beast',
            '(C) 2024 johndoed@example.com\nBeauty and the Beast...'
        )
    WHERE email = 'johndoed@example.com'
    RETURNING id`
);
```

```js
// (c): Object-based syntax (2)
const result = await client.database('public').table('users').update(
    { name: 'John Doe 2025', books: [
        { title: 'Beauty and the Beast', content: '(C) 2024 johndoed@example.com\nBeauty and the Beast...' }
    ] },
    { where: { eq: ['email', { value: 'johndoed@example.com' }] }}
);
```
<!--
> [!TIP]
> 
> Notice that object-based syntax (2) uses the second table name (`books`) as key. In contrast to object-based syntax (1) which lets you optionally qualify the table name, this assumes that the specified table is located within the same schema (`public` in this case) as the base table.
> 
> Another assumption made is that there is only one foreign key in the second table (`books`) referencing the base table (`users`)—i.e. `author`. This is in contrast to object-based syntax (1) which carries the specific foreign key in the path syntax, potentially supporting any number of such references.
>
> An error is thrown where any of these assumptions fails.
-->

> [!NOTE]
>
> For now, this fails where no records were updated by the operation. Also, where more than one record is updated, only the first record has its dimensions processed. Put together, this means that this form of multi-dimensional update only works best where exactly one record is updated.
>
> Both issues will be addressed soon.