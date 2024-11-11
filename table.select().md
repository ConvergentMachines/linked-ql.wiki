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

```ts
table.select(
    arg?: {
        fields?: Field[];
    } & QueryOptions | LimitClause | Callback
): Promise<QueryResult>;
```

| Param    | Description   |
| :------- | :------------ |
| `fields?` | *Optional*. List of fields to select. *(See ➞ [`Field`]().)* Defaults to all fields if omitted. |
| `modifiers?` | *Optional*. Additional query modifiers, such as query clauses, or a callback that recieves the [`SelectStatement`]() instance for building. |
| `arg?` | *Optional*. Single parameter pattern. |

### └ *`QueryOptions`*

```ts
interface QueryOptions {
    where?: WhereClause;
    orderBy?: OrderByClause;
    groupBy?: GroupByClause;
    limit?: LimitClause;
}
```

| Param    | Description   |
| :------- | :------------ |
| `where?` | The `WHERE` clause. *(See ➞ [`WhereClause`](), [The `WHERE` Clause](SELECT#the-where-clause).)* |
| `orderBy?` | The `ORDER BY` clause. *(See ➞ [`OrderByClause`](), [The `ORDER BY` Clause](SELECT#the-orderby-clause))* |
| `groupBy?` | The `GROUP BY` clause. *(See ➞ [`GroupByClause`](), [The `GROUP BY` Clause](SELECT#the-groupby-clause))* |
| `limit?` | The `LIMIT` clause. *(See ➞ [`LimitClause`](), [The `LIMIT` Clause](SELECT#the-limit-clause))* |

### └ *`QueryResult`*

```ts
type QueryResult = Array<object> | object;
```

| Type    | Description   |
| :------- | :------------ |
| `Array<object>` | An array of objects by default. |
| `object` | A single object—when it's *[find by ID](#find-by-id)*. |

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
