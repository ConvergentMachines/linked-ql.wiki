Programmatically perform a `DROP TABLE` operation.

## Syntax

```ts
database.dropTable(
    name: string,
    options?: DropOptions
): Promise<Savepoint | boolean>;
```

| Param    | Type          | Description   |
| :------- | :------------ | :------------ |
| `name` | `string` | An existing table name. |
| `options` | `DropOptions` | Extra parameters for the query—which extends standard [`QueryOptions`](database.query()#syntax). |

**└ `DropOptions`**

| Param    | Type          | Applicable to | Description   |
| :------- | :------------ | :------------ | :------------ |
| `ifExists` | boolean | A flag to conditionally drop the table. |
| `cascade` | boolean | A flag to force-drop the table along with its dependent objects. |

## Return Value

+ `Savepoint | boolean`: a Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](database.query()#return-value))*

## Usage

Drop a table:

```js
const savepoint = await database.dropTable(
    'table_1',
    { desc: 'Dropping for test purposes' }
);
```

Force-drop, if exits:

```js
const savepoint = await database.dropTable(
    'table_1',
    { desc: 'Dropping for test purposes', ifExists: true, cascade: true }
);
```
