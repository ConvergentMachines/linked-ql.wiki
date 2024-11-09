Run an arbitrary query.

## Syntax

```ts
client.query(
    query: string | Statement,
    values?: any[],
    options?: QueryOptions
): Promise<QueryResult>;
```

```ts
client.query(
    query: string | Statement, 
    arg: {
        values?: any[];
    } & QueryOptions
): Promise<QueryResult>;
```

```ts
client.query(
    arg: {
        query: string | Statement;
        values?: any[];
    } & QueryOptions
): Promise<QueryResult>;
```

```ts
type Statement = 
    | SelectStatement 
    | InsertStatement 
    | UpsertStatement 
    | UpdateStatement 
    | DeleteStatement 
    | CreateDatabase 
    | RenameDatabase 
    | AlterDatabase 
    | DropDatabase
    | CreateTable 
    | RenameTable 
    | AlterTable 
    | DropTable;

interface QueryOptions {
    [key: string]: any;
}

type QueryResult = Savepoint | Array<object> | number | null;
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `query` | `string` or `Statement` | An SQL query or a Statement instance. |
| `values` | `Array` | For non-DDL operations, values for parameters in the query. |
| `options` | `QueryOptions` | Extra parameters for the query. |

**└ `QueryOptions`**

| Param    | Type          | Applicable to | Description   |
| :------- | :------------ | :------------ | :------------ |
| `desc` | string | DDL operations | the *commit* description. |
| `noCreateSavepoint` | Boolean | DDL operations | a disable savepoint creation. |
| `inspect` | Boolean | All operations | Log details of the query to the console. |

## Return Value

+ `Array`: the query result set - when it's a DQL operation (`SELECT`) or when it's a DML operation (`INSERT`, `UPDATE`, `DELETE`) with a `RETURNING` clause
+ `number`: a number indicating number of rows processed by the query - when it's a DML operation without a `RETURNING` clause
+ `Savepoint | boolean`: a Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint` - when it's a DDL operation (`CREATE`, `ALTER`, `DROP`, `RENAME`)
+ `Null` - in all other cases

## Usage

<details open><summary>Call patterns</summary>

Three-parameter call pattern:

```js
// Each parameter passed distinctly
await client.query(
    `SELECT * FROM users WHERE name = $1`,
    ['John'],
    options
);
```

Two-parameter call pattern:

```js
// Values passed via second parameter
await client.query(
    `SELECT * FROM users WHERE name = $1`,
    { values: ['John'], ...options }
);
```

Single-parameter call pattern:

```js
// Everything in an object
await client.query({
    query: `SELECT * FROM users WHERE name = $1`,
    values: ['John'],
    ...options
});
```

</details>

<details open><summary>The <code>QueryOptions</code> object</summary>

Pass relevant additional options to a query:

```js
// Inspect query in the console
const rows = await client.query(
    `ALTER TABLE users 
    MODIFY COLUMN id int`,
    { desc: 'Query description', inspect: true }
);
```

</details>

<details open><summary>Return types</summary>

Run a DML operation (`CREATE`, `ALTER`, `DROP`, `RENAME`) and get back a reference to the savepoint associated with it *(See ➞ [Automatic-Schema-Versioning](Automatic-Schema-Versioning))*:

```js
// Savepoint as return type
const savepoint = await client.query(
    `ALTER TABLE users
    RENAME TO accounts`
);
console.log(savepoint.versionTag()); // number

await savepoint.rollback(); // true
```

or a DQL operation (`SELECT`), and get back a result set:

```js
// Array as return type
const rows = await client.query(
    `SELECT * FROM users
    WHERE id = 4`
);
console.log(rows.length); // 1
```

or a DML operation (`INSERT`, `UPDATE`, `DELETE`) with a `RETURNING` clause, and get back a result set:

```js
// Array as return type
const rows = await client.query(
    `INSERT INTO users
    SET name = 'John Doe'
    RETURNING id`
);
console.log(rows.length); // 1
```

or same DML operation without a `RETURNING` clause, and get back a number indicating the number of rows processed by the query:

```js
// Number as return type
const rowCount = await client.query(
    `INSERT INTO users
    SET name = 'John Doe'`
);
console.log(rowCount); // 1
```

</details>
