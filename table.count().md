> *[DOCS](Home) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform a `COUNT` query.

> *See related ➞ [`SELECT`](SELECT)*

## Syntax

```ts
table.count(
    expr?: string | string[],
    clauses?: SelectClauses | Callback,
): Promise<number>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `expr?` | - | Optional expression to pass to the `COUNT()` function; e.g. a column name. Defaults to star `*`. |
| `clauses?` | [`SelectClauses`](table.select()#-selectclauses) | Optional additional query clauses. Can be `Callback`—a callback function that recieves the underlying [`SelectStatement`]() instance for manipulation. |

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
