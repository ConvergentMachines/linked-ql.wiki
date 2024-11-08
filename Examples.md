
## DQL

+ [`SELECT`](#SELECT.md)

## DML

+ [`INSERT`](#INSERT.md)
+ [`UPSERT`](#UPSERT.md)
+ [`UPDATE`](#UPDATE.md)
+ [`DELETE`](#DELETE.md)

## DDL

+ [`CREATE`](#CREATE.md)
+ [`ALTER`](#ALTER.md)
+ [`DROP`](#DROP.md)
+ [`RENAME`](#RENAME.md)

## EXPR


```js
// (a): A non-basic query with parameters
const result = await client.query(
    `SELECT
        name,
        email
    FROM users
    WHERE (role = $1 OR role = $2) AND (
        email IS NOT NULL OR (
            phone IS NOT NULL AND country_code IS NOT NULL
        )
    )`,
    ['admin', 'contributor']
);
```

```js
// (b): API equivalent 1
const result = await client.database('public').table('users').select(
    [ 'name', 'email' ],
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
// (c): API equivalent 2
const result = await client.database('public').table('users').select(
    [ 'name', 'email' ],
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

<details><summary><i>Example 3:</i></summary>

```js
// (a): A non-basic query with order by
const result = await client.query(
    `SELECT
        name,
        email
    FROM users
    WHERE role IS NOT NULL AND COALESCE(email, phone) IS NOT NULL)
    ORDER BY
        CASE role WHEN 'admin' THEN 1 WHEN 'contributor' THEN 2 ELSE 3 END ASC,
        CASE WHEN phone IS NULL THEN 0 ELSE 1 END DESC,
        name ASC`
);
```

```js
// (b): API equivalent 1
const result = await client.database('public').table('users').select(
    [ 'name', 'email' ],
    { where: [
        { isNotNull: 'role' },
        { isNotNull: { fn: ['COALESCE', 'email', 'phone'] } }
    ], orderBy: [
        { expr: {
            switch: 'role',
            cases: [
                { when: { value: 'admin' }, then: 1 },
                { when: { value: 'contributor' }, then: 2 }
            ],
            default: 0
        }, asc: true },
        { expr: {
            cases: [ { when: { isNull: 'phone' }, then: 0 } ],
            default: 1
        }, desc: true },
        { expr: 'name', asc: true }
    ] }
);
```

```js
// (c): API equivalent 2
const result = await client.database('public').table('users').select(
    [ 'name', 'email' ],
    { where: [
        (q) => q.isNotNull('role'),
        (q) => q.isNotNull((r) => r.fn('COALESCE', 'email', 'phone'))
    ], orderBy: [
        (q) => q.expr(
            (r) => r.switch('role').cases(
                (s) => s.when((t) => t.value('admin')).then(1),
                (s) => s.when((t) => t.value('contributor')).then(2)
            ).default(3)
        ).asc(),
        (q) => q.expr(
            (r) => r.cases(
                (s) => s.when((t) => t.isNull('phone')).then(0)
            ).default(1)
        ).desc(),
        (q) => q.expr('name').asc()
    ] }
);
```

</details>

<details><summary><i>Example 4:</i></summary>

```js
// (a): A basic query with JSON formatting
const result = await client.query(
    `SELECT
        name,
        { email, phone AS mobile } AS contact1,
        [ email, phone ] AS contact2
    FROM users`
);
```

```js
// (b): API equivalent 1
const result = await client.database('public').table('users').select([
    { expr: 'name' },
    { expr: {
        jsonObject: ['email', { expr: 'phone', as: 'mobile'}]
    }, as: 'contact1' },
    { expr: {
        jsonArray: ['email', 'phone']
    }, as: 'contact2' }
]);
```

```js
// (c): API equivalent 2
const result = await client.database('public').table('users').select([
    (q) => q.expr('name'),
    (q) => q.expr(
        (r) => r.jsonObject('email', (s) => s.expr('phone').as('mobile'))
    ).as('contact1'),
    (q) => q.expr(
        (r) => r.jsonArray('email', 'phone')
    ).as('contact2')
]);
```

</details>

<details><summary><i>Example 5:</i></summary>
 
```js
// (a): A path-based relational query
const result = await client.query(
    `SELECT
        title,
        content,
        author ~> name AS author_name
    FROM books
    WHERE author ~> role = $1`,
    ['admin']
);
```

```js
// (b): API equivalent 1
const result = await client.database('public').table('books').select(
    { fields: [
        { expr: 'title' },
        { expr: 'content' },
        { expr: {
            path: ['author', '~>', 'name']
        }, as: 'author_name' }
    ], where: [
        { eq: [
            { path: ['author', '~>', 'role'] },
            { binding: ['admin'] }
        ] }
    ] }
);
```

```js
// (c): API equivalent 2
const result = await client.database('public').table('books').select(
    { fields: [
        (q) => q.expr('title'),
        (q) => q.expr('content'),
        (q) => q.expr(
            (r) => r.path('author', '~>', 'name')
        ).as('author_name'),
    ], where: [
        (q) => q.eq(
            (r) => r.path('author', '~>', 'role'),
            (r) => r.binding('admin')
        )
    ] }
);
```

</details>

<details><summary><i>Example 6:</i></summary>

```js
// (a): Same relational query with formatting
const result = await client.query(
    `SELECT
        title,
        content,
        author: { name, email } AS author
    FROM books
    WHERE author ~> role = $1`,
    ['admin']
);
```

```js
// (b): API equivalent 1
const result = await client.database('public').table('books').select(
    { fields: [
        { expr: 'title' },
        { expr: 'content' },
        { expr: {
            path: ['author', '~>', { jsonObject: ['name', 'email'] }]
        }, as: 'author' }
    ], where: [
        { eq: [
            { path: ['author', '~>', 'role'] },
            { binding: ['admin'] }
        ] }
    ] }
);
```

```js
// (c): API equivalent 2
const result = await client.database('public').table('books').select(
    { fields: [
        (q) => q.expr('title'),
        (q) => q.expr('content'),
        (q) => q.expr(
            (r) => r.path('author', '~>', (s) => s.jsonObject('name', 'email'))
        ).as('author'),
    ], where: [
        (q) => q.eq(
            (r) => r.path('author', '~>', 'role'),
            (r) => r.binding('admin')
        )
    ] }
);
```

</details>

