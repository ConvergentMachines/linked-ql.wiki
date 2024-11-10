Programmatically perform a `DROP DATABASE` operation.

## Syntax

```ts
client.dropDatabase(
    name: string,
    options?: DropOptions
): Promise<Savepoint | boolean>;
```

| Param    | Description   |
| :------- | :------------ |
| `name` | An existing database name. |
| `options` | Extra parameters for the query—which extends standard [`QueryOptions`](client.query()#syntax). |

**└ `DropOptions`**

| Param    | Applicable to | Description   |
| :------- | :------------ | :------------ |
| `ifExists` | A flag to conditionally drop the database. |
| `cascade` | A flag to force-drop the database along with its dependent objects. |

## Return Value

+ A Savepoint instance *(See ➞ [`Savepoint`](Savepoint-API))* or the boolean `true` when savepoint creation has been disabled via `options.noCreateSavepoint`; *(Compare ➞ [Query Return Value](client.query()#return-value))*

## Usage

Drop a database:

```js
const savepoint = await client.dropDatabase(
    'database_1',
    { desc: 'Dropping for test purposes' }
);
```

Force-drop, if exits:

```js
const savepoint = await client.dropDatabase(
    'database_1',
    { desc: 'Dropping for test purposes', ifExists: true, cascade: true }
);
```
