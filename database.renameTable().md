> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Programmatically perform a `RENAME TABLE` operation.

> *See ➞ [ALTER TABLE](ALTER-TABLE)*

## Syntax

```ts
database.renameTable(
    fromName: string,
    toName: string,
    options?: QueryOptions
): Promise<DDLResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `fromName` | - | An existing table name. |
| `toName` | - | The intended new table name. |
| `options` | [`QueryOptions`](client.query()#-queryoptions) | Optional extra parameters for the query. |

| Interface | Description   |
| :------------ | :------------ |
| [DDLResult](client.query()#-ddlresult) | The result type for DDL operations. |

## Usage

Rename a table:

```js
const savepoint = await database.renameTable(
    'table_1',
    'table_1_new',
    { desc: 'Just testing table rename' }
);
```
