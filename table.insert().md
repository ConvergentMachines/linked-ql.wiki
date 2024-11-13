> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform an `INSERT` query.

> *See related ➞ [`INSERT`](INSERT)*

## Syntax

```ts
table.insert(
    entry: Entry,
    modifiers?: InsertOptions | Callback,
): Promise<InsertResult>;
```

```ts
table.insert(
    entries: Entry[],
    modifiers?: InsertOptions | Callback,
): Promise<InsertResult>;
```

```ts
table.insert(
    columns: Column[],
    valueMatrix: any[][],
    modifiers?: InsertOptions | Callback,
): Promise<InsertResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `entry` | [`Entry`](#-entry) | A key/value data object. |
| `entries` | [`Entry`](#-entry) | An array of data objects. |
| `columns` | [`Column`](#-column) | An array of columns. |
| `valueMatrix` | - | A two-dimensional array of values; i.e. an array of values to a row. |
| `modifiers?` | [`InsertOptions`](#-insertoptions) | Optional additional query modifiers. Can be `Callback`—a callback function that recieves the underlying [`InsertStatement`]() instance for manipulation. |

### └ *`InsertOptions`*

```ts
interface InsertOptions {
    returning?: Field[];
}
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `returning?` | [`Field`]() | Optional list of fields to return from the just created records. |

### └ *`InsertResult`*

```ts
type InsertResult = number | Array<object> | object;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `number` | - | The default *insert* result—a number indicating the number of records created. |
| `object` | - | The *insert* result of the first call pattern in combination with a `RETURNING` clause—an object representing the created record. |
| `Array<object>` | - | The *insert* result of the second and third call patterns in combination with a `RETURNING` clause—an array of objects representing the created records. |

## Usage

### Call patterns

Single-entry insert:

```js
// Single object as payload
await table.insert(
    { first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'}
);
```

Multi-entry insert:

```js
// Multiple objects as payload
await table.insert([
    { first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'},
    { first_name: 'James', last_name: 'Clerk', email: 'jamesclerk@example.com'}
]);
```

Columns/values insert:

```js
// Columns list and values passed distinctly
await table.insert(
    ['first_name', 'last_name', 'email'],
    [
        ['John', 'Doe', 'johndoe@example.com'],
        ['James', 'Clerk', 'jamesclerk@example.com'],
    ]
);
```

### Returning records

Return the just created record (object):

```js
// ...limited to just the "id" column
const result = await table.insert(
    { first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'},
    { returning: ['id'] }
);
```

Return the just created records (array):

```js
// ...limited to just the "id" column per record
const result = await table.insert(
    [
        { first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'}
    ],
    { returning: ['id'] }
);
```

### Multi-dimensional insert

> *See also ➞ [Magic Paths](Magic-Paths)*

Insert a multi-dimensional record:

```js
// Structured multi-dimensional INSERT | MANY-TO-ONE
// DESC: for each book entry CREATED, CREATE a user with specified name and email, RETURNING entire tree
const result = await table.insert(
    [ 'title', 'content', { path: ['author', { columns: ['name', 'email'] }]} ],
    [
        ['Beauty and the Beast', '(C) 2024 johndoed@example.com\nBeauty and the Beast...', [
            'John Doe',
            'johndoed@example.com'
        ]],
        ['The Secrets of Midnight Garden', '(C) 2024 aliceblue@example.com\nThe Secrets of Midnight Garden...', [
            'Alice Blue',
            'aliceblue@example.com'
        ]]
    ],
    { returning: ['*'] }
);
```

> *See ➞ Magic Paths ➞ [Example 7](Magic-Paths#example-7)*