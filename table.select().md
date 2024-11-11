> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [DQL](DQL) • [Table](Table-API) • [`table.select()`](table.select())*

-------------------

> *See also ➞ [`SELECT`](SELECT)*

Programmatically perform an `SELECT` query.

## Syntax

```ts
table.select(
    fields?: Field[],
    modifiers?: QueryOptions | LimitClause | Callback,
): Promise<QueryResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `fields?` | [`Field`]() | List of fields to select. Defaults to all fields if omitted. |
| `modifiers?` | [`QueryOptions`](#-queryoptions)<br>[`LimitClause`]() | Additional query modifiers, which can be `Callback`—a callback function that recieves the [`SelectStatement`]() instance for building. |

```ts
table.select(
    arg?: {
        fields?: Field[];
    } & QueryOptions | LimitClause | Callback
): Promise<QueryResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `arg?` | [`Field`]()<br>[`QueryOptions`](#-queryoptions)<br>[`LimitClause`]() | Single parameter pattern, which can be `Callback`—a callback function that recieves the [`SelectStatement`]() instance for building. |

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
| `where?` | [`WhereClause`]() | The [`WHERE`](SELECT#the-where-clause) clause. |
| `orderBy?` | [`OrderByClause`]() | The [`ORDER BY`](SELECT#the-orderby-clause) clause. |
| `groupBy?` | [`GroupByClause`]() | The [`GROUP BY`](SELECT#the-groupby-clause) clause. |
| `limit?` | [`LimitClause`]() | The [`LIMIT`](SELECT#the-limit-clause) clause. |

### └ *`QueryResult`*

```ts
type QueryResult = Array<object> | object;
```

| Type     | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `Array<object>` | - | An array of objects—the default query result. |
| `object` | - | A single object—the result of *[find by ID](#find-by-id)*. |

## Usage

### Call Patterns

Two-parameter call pattern:

```js
/**
 * SELECT first_name, last_name, email
 * LIMIT 4
 */
const result = await table.select(['first_name', 'last_name', 'email'], 4);
```

Single-parameter call pattern:

```js
/**
 * SELECT first_name, last_name, email
 */
const result = await table.select(['first_name', 'last_name', 'email']);
```

```js
/**
 * SELECT *
 * LIMIT 4
 */const result = await table.select(4);
```

```js
/**
 * SELECT first_name, last_name, email
 * LIMIT 4
 */
const result = await table.select({
    fields: ['first_name', 'last_name', 'email'],
    limit: 4
});
```

Zero-parameter call pattern:

```js
/**
 * SELECT *
 */
const result = await table.select();
```

### Find By ID

Find by ID—with actual ID name automatically figured by Linked QL:

```js
/**
 * SELECT *
 * WHERE automatically_figured_primary_key_name = 4
 */
const result = await table.select({ where: 1 });
console.log(result); // single result object
```
