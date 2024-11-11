> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform an `UPDATE` query.

> *See also ➞ [`UPDATE`](UPDATE)*

## Syntax

```ts
table.update(
    entry: Entry,
    modifiers?: UpdateOptions | Callback,
): Promise<UpdateResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `entry` | [`Entry`](#-entry) | A key/value data object. |
| `modifiers?` | [`UpdateOptions`](#-insertoptions) | Optional additional query modifiers. Can be `Callback`—a callback function that recieves the underlying [`UpdateStatement`]() instance for building. |

### └ *`UpdateOptions`*

```ts
interface UpdateOptions {
    where?: WhereClause;
    returning?: Field[];
}
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `where?` | [`WhereClause`]() | Optional [`WHERE`](UPDATE#the-where-clause) clause. |
| `returning?` | [`Field`]() | Optional list of fields to return from the just created records. |

### └ *`UpdateResult`*

```ts
type UpdateResult = number | Array<object> | object;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `number` | - | The default *update* result—a number indicating the number of records updated. |
| `Array<object>` | - | The default *update* result when a `RETURNING` clause is specified—an array of objects representing the updated records. |
| `object` | - | The *update* result when a `RETURNING` clause is specified in combination with a *[find-one](#find-one)* condition—an object representing the updated record. |

## Usage

### Basic Call Pattern

Update all records:

```js
// { where: true } being a good practice
await table.update(
    { updated_at: new Date }, 
    { where: true }
);
```

### Find One

Find by ID—with actual ID name automatically figured by Linked QL:

```js
/**
 * UPDATE ...
 * WHERE automatically_figured_primary_key_name = 4
 */
await table.select(
    { first_name: 'John', last_name: 'Doe' },
    { where: 4 }
);
```

### Returning Records

Return the just updated records (array):

```js
// Update all records that match and return all
const updatedRecords = await table.update(
    { first_name: 'John', last_name: 'Doe' },
    { where: {
        eq: ['email', { value: 'johndoe@example.com' }]
    }, returning: ['*'] }
);
```

Return the just updated record (object):

```js
// A "find-one" condition
const updatedRecord = await table.update(
    { first_name: 'John', last_name: 'Doe' },
    { where: 4, returning: ['*'] }
);
```












### Returning Records

Return the just created record (object):

```js
// ...limited to just the "id" column
const insertedRows = await table.insert(
    { first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'},
    { returning: ['id'] }
);
```

Return the just created records (array):

```js
// ...limited to just the "id" column per record
const insertedRows = await table.insert(
    [
        { first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'}
    ],
    { returning: ['id'] }
);
```

### Find-by-ID