> *[DOCS](Home) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform an `UPDATE` query.

> *See related ➞ [`UPDATE`](UPDATE)*

## Syntax

```ts
table.update(
    spec: UpdateSpec | Callback
): Promise<UpdateResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `spec` | [`UpdateSpec`](#-updatespec) | The update spec. Can be `Callback`—a callback function that recieves the underlying [`UpdateStatement`]() instance for manipulation. |

### └ *`UpdateSpec`*

```ts
interface UpdateSpec {
    data?: Data;
    set?: any[][];
    where?: WhereClause;
    returning?: Field[];
}
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `data?` | [`Data`]() | An optional key/value data object. |
| `set?` | - | An optional array of key/value assignments. Required if `data` is not specified. |
| `where?` | [`WhereClause`]() | An optional [`WHERE`](UPDATE#the-where-clause) clause. |
| `returning?` | [`Field`]() | Optional list of fields to return from the updated records. |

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

Update all records:

```js
await table.update({
    data: { updated_at: new Date }, 
    where: true
});
```

> *See more ➞ [`UPDATE`](UPDATE)*

## Find One

Find by ID—with actual ID name automatically figured by Linked QL:

```js
await table.select({
    data: {
        first_name: 'John',
        last_name: 'Doe'
    },
    where: 4
});
```

## Returning Records

Return the just updated records (array):

```js
const updatedRecords = await table.update({
    data: {
        first_name: 'John',
        last_name: 'Doe'
    },
    where: { eq: ['email', { value: 'johndoe@example.com' }] },
    returning: '*'
});
```

Return the just updated record (object):

```js
const updatedRecord = await table.update({
    data: {
        first_name: 'John',
        last_name: 'Doe'
    },
    where: 4,
    returning: '*'
});
```
