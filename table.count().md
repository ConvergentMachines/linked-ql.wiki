> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform a `COUNT` query.

> *See related ➞ [`SELECT`](SELECT)*

## Syntax

```ts
table.count(
    expr?: any,
    modifiers?: CountOptions | Callback,
): Promise<number>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `expr?` | - | Optional expression to pass to the `COUNT()` function; e.g. a column name. Defaults to star `*`. |
| `modifiers?` | [`CountOptions`](#-countoptions) | Optional additional query modifiers. Can be `Callback`—a callback function that recieves the underlying [`SelectStatement`]() instance for manipulation. |

### └ *`CountOptions`*

```ts
interface CountOptions {
    where?: WhereClause;
}
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `where?` | [`WhereClause`]() | An optional [`WHERE`](SELECT#the-where-clause) clause. |

## Usage

### Call patterns

Count on all columns:

```js
// COUNT *
const rowCount = await table.count();
```

Count on a column:

```js
// Number of rows where column_1 isn't null
const rowCount = await table.count('column_1');
```

Add filters:

```js
// Number of rows where column_1 isn't null and the extra conditions are also satisfied
const rowCount = await table.count(
    [ 'column_1' ],
    { where: { eq: ['col1', { value: 'val1' }] } }
);
```

```js
// Number of rows where conditions are satisfied
const rowCount = await table.count(
    { where: { eq: ['col1', { value: 'val1' }] } }
);
```
