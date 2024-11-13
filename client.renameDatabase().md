> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Client API](Client-API)*

-------------------

Programmatically perform a `RENAME DATABASE` operation.

> *See related ➞ [ALTER DATABASE](ALTER-DATABASE)*

## Syntax

```ts
client.renameDatabase(
    fromName: string,
    toName: string,
    options?: AlterDatabaseOptions
): Promise<AlterDatabaseResult>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `fromName` | - | An existing database name. |
| `toName` | - | The intended new database name. |
| `options?` | [`AlterDatabaseOptions`](client.query()#-alterdatabaseoptions) | Optional extra parameters for the operation. |

| Interface | Description   |
| :------------ | :------------ |
| [`AlterDatabaseResult`](client.alterDatabase()#-alterdatabaseresult) | The result type for an `ALTER DATABASE` operation. |

## Usage

Rename a database:

```js
await client.renameDatabase(
    'database_1',
    'database_1_new',
    { desc: 'Alter description' }
);
```
