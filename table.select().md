> *[DOCS](Home) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform a `SELECT` query.

> *See related ➞ [`SELECT`](SELECT)*

## Syntax

```ts
table.select(
    spec?: SelectSpec | Callback
): Promise<QueryResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `spec?` | [`SelectSpec`](#-selectspec) | Optional select spec. Can be `Callback`—a callback function that recieves the underlying [`SelectStatement`]() instance for manipulation. |

### └ *`SelectSpec`*

```ts
interface SelectSpec {
    fields?: string | Field[];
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
| `fields?` | [`Field`]() | Optional list of fields to select. Defaults to all fields if omitted. |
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

Select specific fields from first 4 records:

```js
const result = await table.select({
    fields: ['first_name', 'last_name', 'email'],
    limit: 4
});
```

Select all fields from all records:

```js
const result = await table.select();
```

> *See more ➞ [`SELECT`](SELECT)*

## Find One

Find by ID—with actual ID name automatically figured by Linked QL:

```js
const result = await table.select({ where: 4 });
console.log(result); // single result object
```
