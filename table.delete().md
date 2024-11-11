> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform an `DELETE` query.

> *See also ➞ [`DELETE`](DELETE)*

## Syntax

```ts
table.delete(
    modifiers?: DeleteOptions | Callback,
): Promise<DeleteResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `modifiers?` | [`DeleteOptions`](#-insertoptions) | Optional additional query modifiers. Can be `Callback`—a callback function that recieves the underlying [`DeleteStatement`]() instance for building. |

### └ *`DeleteOptions`*

```ts
interface DeleteOptions {
    where?: WhereClause;
    returning?: Field[];
}
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `where?` | [`WhereClause`]() | Optional [`WHERE`](DELETE#the-where-clause) clause. |
| `returning?` | [`Field`]() | Optional list of fields to return from the just created records. |

### └ *`DeleteResult`*

```ts
type DeleteResult = number | Array<object> | object;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `number` | - | The default *delete* result—a number indicating the number of records deleted. |
| `Array<object>` | - | The default *delete* result when a `RETURNING` clause is specified—an array of objects representing the deleted records. |
| `object` | - | The *delete* result when a `RETURNING` clause is specified in combination with a *[find-one](#find-one)* condition—an object representing the deleted record. |

## Usage

### Basic Call Pattern

Delete all records:

```js
// { where: true } being a good practice
await table.delete(
    { where: true }
);
```

### Find One

Find by ID—with actual ID name automatically figured by Linked QL:

```js
/**
 * DELETE ...
 * WHERE automatically_figured_primary_key_name = 4
 */
await table.select(
    { where: 4 }
);
```

### Returning Records

Return the just deleted records (array):

```js
// Delete all records that match and return all
const deletedRecords = await table.delete(
    { where: {
        eq: ['email', { value: 'johndoe@example.com' }]
    }, returning: ['*'] }
);
```

Return the just deleted record (object):

```js
// A "find-one" condition
const deletedRecord = await table.delete(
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