> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Database API](Database-API)*

-------------------

Programmatically perform a `DROP TABLE` operation.

> *See ➞ [DROP TABLE](DROP-TABLE)*

## Syntax

```ts
database.dropTable(
    name: string,
    options?: DropOptions
): Promise<DDLResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `name` | - | An existing table name. |
| `options?` | [`DropOptions`](#-dropoptions) | Optional extra parameters for the query. |

| Interface | Description   |
| :------------ | :------------ |
| [DDLResult](client.query()#-ddlresult) | The result type for DDL operations. |

## └ *`DropOptions`*

```ts
type DropOptions = {
    ifExists?: boolean;
    cascade?: boolean;
} & QueryOptions;
```

| Param    | Interfaces | Description   |
| :------- | :------------ | :------------ |
| `ifExists?` | - | An optional flag that adds an `EXISTS` check to the operation. Defaults to false. |
| `cascade?` | - | An optional flag that adds a `CASCADE` clause to the operation. Defaults to false. |

| Interface | Description   |
| :------------ | :------------ |
| [QueryOptions](client.query()#-queryoptions) | Inherited options. |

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
