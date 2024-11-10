Programmatically perform an `SELECT` query.

## Syntax

```ts
table.select(
    fields?: Field[],
    modifiers?: QueryOptions | Limit | Callback,
): Promise<QueryResult>;
```

```ts
table.select(
    arg?: {
        fields?: Field[];
    } & QueryOptions | Limit | Callback
): Promise<QueryResult>;
```

```ts
type Field = 
    | string 
    | { expr: any, as?: string } 
    | Function;

interface QueryOptions {
    where?: any;
    limit?: Limit;
}

type Limit = number;
type Callback = function;

type QueryResult = Array<object> | object;
```

| Param    | Description   |
| :------- | :------------ |
| `fields?` | Fields list. |
| `modifiers?` | Query modifiers. |

**└ `QueryOptions`**

| Param    | Description   |
| :------- | :------------ |
| `where` | The *where* clause. |
| `limit` | The *limit* clause. |

## Return Value

+ A Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](client.query()#return-value))*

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
