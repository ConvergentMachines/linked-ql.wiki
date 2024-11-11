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
| `fields?` | Fields list. |
| `modifiers?` | Query modifiers. |

### └ *`QueryOptions`*

```ts
interface QueryOptions {
    where?: WhereClause;
    limit?: LimitClause;
    orderBy?: OrderByClause;
    groupBy?: GroupByClause;
}
```

| Param    | Description   |
| :------- | :------------ |
| `where?` | The [`WHERE` clause](SELECT#the-where-clause). |
| `limit?` | The [`LIMIT` clause](SELECT#the-limit-clause). |
| `orderBy?` | The [`ORDER BY` clause](SELECT#the-orderby-clause). |
| `groupBy?` | The [`GROUP BY` clause](SELECT#the-groupby-clause). |

### └ *`QueryResult`*

```ts
type QueryResult = Array<object> | object;
```

| Type    | Description   |
| :------- | :------------ |
| `Array<object>` | An array of objects by default. |
| `object` | A single object. |

## Usage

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

Find by ID (with actual ID column name automatically figured by Linked QL):

```js
/**
 * SELECT *
 * WHERE automatically_figured_primary_key_name = 4
 */
const result = await table.select({ where: 1 });
console.log(result); // single result object
```
