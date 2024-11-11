> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Programmatically perform an `ALTER TABLE` operation.

> *See ➞ [ALTER TABLE](ALTER-TABLE)*

## Syntax

```ts
database.alterTable(
    alterSpec: string,
    callback: (tableSchema: TableSchemaAPI) => void,
    options?: AlterOptions
): Promise<DDLResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `alterSpec` | - | A table name. |
| `callback` | [TableSchemaAPI]() | A callback function that recieves the requested schema. This can be async. |
| `options?` | [`AlterOptions`](#-alteroptions) | Optional extra parameters for the query. |

| Interface | Description   |
| :------------ | :------------ |
| [DDLResult](client.query()#-ddlresult) | The result type for DDL operations. |

### └ *`AlterOptions`*

```ts
type AlterOptions = {
    cascadeRule?: boolean;
    existsChecks?: boolean;
} & QueryOptions;
```

| Param    | Interfaces | Description   |
| :------- | :------------ | :------------ |
| `cascadeRule` | - | A flag that adds `CASCADE` flags to subtree manipulations. Defaults to false. *(See ➞ ALTER TABLE ➞ [Managing Columns](ALTER-TABLE#manage-columns))* |
| `existsChecks` | - | A flag that adds `EXISTS` checks to subtree manipulations. Defaults to false. *(See ➞ ALTER TABLE ➞ [Managing columns](ALTER-TABLE#manage-columns))* |

| Interface | Description   |
| :------------ | :------------ |
| [QueryOptions](client.query()#-queryoptions) | Inherited options. |

## Usage

Change table name:

```js
// Change DB name
const savepoint = await database.alterTable(
    'table_1',
    (tableSchema) => {
        tableSchema.name('table_1_new');
    },
    { desc: 'Renaming for testing purposes' }
);
```
