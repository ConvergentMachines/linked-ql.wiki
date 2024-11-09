Programmatically perform a `RENAME DATABASE` operation.

## Syntax

```ts
client.renameDatabase(
    fromName: string,
    toName: string,
    options?: QueryOptions
): Promise<Savepoint | boolean>;
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `fromName` | `string` | An existing database name. |
| `toName` | `string` | The intended new database name. |
| `options` | `QueryOptions` | Standard [`QueryOptions`](client.query()#syntax). |

## Return Value

+ `Savepoint | boolean`: a Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](client.query()#return-value))*

## Usage

Rename a database:

```js
const savepoint = await client.renameDatabase(
    'database_1',
    'database_1_new',
    { desc: 'Just testing database rename' }
);
```
