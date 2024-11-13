> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Programmatically perform a `RENAME TABLE` operation.

> *See related ➞ [ALTER TABLE](ALTER-TABLE)*

## Syntax

```ts
database.renameTable(
    fromName: string,
    toName: string,
    options?: AlterTableOptions
): Promise<AlterTableResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `fromName` | - | An existing table name. |
| `toName` | - | The intended new table name. |
| `options?` | [`AlterTableOptions`](database.alterTable()#-altertableoptions) | Optional extra parameters for the operation. |

| Interface | Description   |
| :------------ | :------------ |
| [`AlterTableResult`](database.alterTable()#-altertableresult) | The result type for an `ALTER TABLE` operation. |

## Usage

Rename a table:

```js
await database.renameTable(
    'table_1',
    'table_1_new',
    { desc: 'Alter description' }
);
```
