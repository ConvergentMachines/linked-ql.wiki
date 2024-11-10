Programmatically perform a `RENAME TABLE` operation.

## Syntax

```ts
database.renameTable(
    fromName: string,
    toName: string,
    options?: QueryOptions
): Promise<Savepoint | boolean>;
```

| Param    | Description   |
| :------- | :------------ |
| `fromName` | An existing table name. |
| `toName` | The intended new table name. |
| `options` | Standard [`QueryOptions`](database.query()#syntax). |

## Return Value

+ `Savepoint | boolean`: a Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](database.query()#return-value))*

## Usage

Rename a table:

```js
const savepoint = await database.renameTable(
    'table_1',
    'table_1_new',
    { desc: 'Just testing table rename' }
);
```
