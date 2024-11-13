> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform a `SELECT` query.

> *See related ➞ [`SELECT`](SELECT)*

## Syntax

```ts
table.select(
    fields?: Field[],
    modifiers?: QueryOptions | LimitClause | Callback,
): Promise<QueryResult>;
```

```ts
table.select(
    arg?: {
        fields?: Field[];
    } & QueryOptions | LimitClause | Callback
): Promise<QueryResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `fields?` | [`Field`]() | Optional list of fields to select. Defaults to all fields if omitted. |
| `modifiers?` | [`QueryOptions`](#-queryoptions)<br>[`LimitClause`]() | Optional additional query modifiers. Can be `Callback`—a callback function that recieves the underlying [`SelectStatement`]() instance for manipulation. |
| `arg?` | [`Field`]()<br>[`QueryOptions`](#-queryoptions)<br>[`LimitClause`]() | Optional argument for a single-parameter call pattern. Can be `Callback`—a callback function that recieves the underlying [`SelectStatement`]() instance for manipulation. |

### └ *`QueryOptions`*

```ts
interface QueryOptions {
    where?: WhereClause;
    orderBy?: OrderByClause;
    groupBy?: GroupByClause;
    limit?: LimitClause;
}
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `where?` | [`WhereClause`]() | An optional [`WHERE`](SELECT#the-where-clause) clause. |
| `orderBy?` | [`OrderByClause`]() | An optional [`ORDER BY`](SELECT#the-orderby-clause) clause. |
| `groupBy?` | [`GroupByClause`]() | An optional [`GROUP BY`](SELECT#the-groupby-clause) clause. |
| `limit?` | [`LimitClause`]() | An optional [`LIMIT`](SELECT#the-limit-clause) clause. |

### └ *`QueryResult`*

```ts
type QueryResult = Array<object> | object;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `Array<object>` | - | An array of objects—the default query result. |
| `object` | - | A single object—the result of a *[find-one](#find-one)* query. |

## Usage

### Call patterns

Two-parameter call pattern:

```js
// Fields list and query limit passed distinctly
const result = await table.select(['first_name', 'last_name', 'email'], 4);
```

Single-parameter call pattern:

```js
// Fields list only
const result = await table.select(['first_name', 'last_name', 'email']);
```

```js
// Query limit only
const result = await table.select(4);
```

```js
// Fields list and query limit passed together
const result = await table.select({
    fields: ['first_name', 'last_name', 'email'],
    limit: 4
});
```

Zero-parameter call pattern:

```js
// A SELECT * query
const result = await table.select();
```

### Find one

Find by ID—with actual ID name automatically figured by Linked QL:

```js
/**
 * SELECT *
 * WHERE automatically_figured_primary_key_name = 4
 */
const result = await table.select(
    { where: 4 }
);
console.log(result); // single result object
```

### Multi-dimensional query

> *See also ➞ [Magic Paths](Magic-Paths)*

Select a multi-dimensional record:

```js
// Structured relational query | MANY-TO-ONE
// DESC: Tie-in structure from the users table
const result = await table.select(
    [ 'title', 'content', { expr: {
        path: ['author', { fields: ['name', 'email'] }]
    }, as: 'author' } ],
    { where: { eq: [
        { path: ['author', '~>', 'role'] },
        { binding: ['admin'] }
    ] } }
);
```

> *See ➞ Magic Paths ➞ [Example 2](Magic-Paths#example-2)*