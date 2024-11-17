> *[DOCS](Home) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform a `SELECT` query.

> *See related ➞ [`SELECT`](SELECT)*

## Syntax

```ts
table.select(
    fields?: string | Field[],
    clauses?: SelectClauses | Callback,
): Promise<QueryResult>;
```

```ts
table.select(
    arg?: {
        fields?: string | Field[];
    } & SelectClauses | Callback
): Promise<QueryResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `fields?` | [`Field`]() | Optional list of fields to select. Defaults to all fields if omitted. |
| `clauses?` | [`SelectClauses`](#-queryoptions) | Optional additional query clauses. Can be `Callback`—a callback function that recieves the underlying [`SelectStatement`]() instance for manipulation. |
| `arg?` | [`Field`]()<br>[`SelectClauses`](#-queryoptions) | Optional argument for a single-parameter call pattern. Can be `Callback`—a callback function that recieves the underlying [`SelectStatement`]() instance for manipulation. |

### └ *`SelectClauses`*

```ts
interface SelectClauses {
    where?: WhereClause;
    orderBy?: OrderByClause;
    limit?: LimitClause;
    offset?: OffsetClause;
    leftJoin?: LeftJoinClause;
    rightJoin?: RightJoinClause;
    innerJoin?: InnerJoinClause;
    crossJoin?: CrossJoinClause;
    fullJoin?: FullJoinClause;
    joins?: (LeftJoinClause | RightJoinClause | InnerJoinClause | CrossJoinClause | FullJoinClause)[];
    groupBy?: GroupByClause;
    having?: HavingClause;
    window?: WindowClause;
}
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `where?` | [`WhereClause`]() | An optional [`WHERE`](SELECT#the-where-clause) clause. |
| `orderBy?` | [`OrderByClause`]() | An optional [`ORDER BY`](SELECT#the-order-by-clause) clause. |
| `limit?` | [`LimitClause`]() | An optional [`LIMIT`](SELECT#the-limit-clause) clause. |
| `offset?` | [`OffsetClause`]() | An optional [`OFFSET`](SELECT#the-offset-clause) clause. |
| `leftJoin?` | [`LeftJoinClause`]() | An optional [`LEFT JOIN`](SELECT#the-join-clause) clause. |
| `rightJoin?` | [`RightJoinClause`]() | An optional [`RIGHT JOIN`](SELECT#the-join-clause) clause. |
| `innerJoin?` | [`InnerJoinClause`]() | An optional [`INNER JOIN`](SELECT#the-join-clause) clause. |
| `crossJoin?` | [`CrossJoinClause`]() | An optional [`CROSS JOIN`](SELECT#the-join-clause) clause. |
| `fullJoin?` | [`FullJoinClause`]() | An optional [`FULL JOIN`](SELECT#the-join-clause) clause. |
| `joins?` | [`LeftJoinClause`]()<br>[`RightJoinClause`]()<br>[`InnerJoinClause`]()<br>[`CrossJoinClause`]()<br>[`FullJoinClause`]() | An optional list of [`JOIN`](SELECT#the-join-clause) clauses. |
| `groupBy?` | [`GroupByClause`]() | An optional [`GROUP BY`](SELECT#the-group-by-clause) clause. |
| `having?` | [`HavingClause`]() | An optional [`HAVING`](SELECT#the-having-clause) clause. |
| `window?` | [`WindowClause`]() | An optional [`WINDOW`](SELECT#the-window-clause) clause. |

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
const result = await table.select(['first_name', 'last_name', 'email'], { limit: 4 });
```

Single-parameter call pattern:

```js
// Query limit only
const result = await table.select('first_name');
```

```js
// Fields list only
const result = await table.select(['first_name', 'last_name', 'email']);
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
        rpath: ['author', { fields: ['name', 'email'] }]
    }, as: 'author' } ],
    { where: { eq: [
        { path: ['author', '~>', 'role'] },
        { binding: ['admin'] }
    ] } }
);
```

> *See ➞ Magic Paths ➞ [Example 2](Magic-Paths#example-2)*