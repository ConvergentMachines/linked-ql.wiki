> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Client API](Client-API)*

-------------------

Programmatically perform a `RENAME DATABASE` operation.

> *See also ➞ [ALTER DATABASE](ALTER-DATABASE)*

## Syntax

```ts
client.renameDatabase(
    fromName: string,
    toName: string,
    options?: QueryOptions
): Promise<DDLResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `fromName` | - | An existing database name. |
| `toName` | - | The intended new database name. |
| `options` | [`QueryOptions`](client.query()#-queryoptions) | Optional extra parameters for the query. |

| Interface | Description   |
| :------------ | :------------ |
| [DDLResult](client.query()#-ddlresult) | The result type for DDL operations. |

## Usage

Rename a database:

```js
const savepoint = await client.renameDatabase(
    'database_1',
    'database_1_new',
    { desc: 'Just testing database rename' }
);
```
