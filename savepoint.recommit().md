> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Perform a recommit.

> *See related ➞ [`savepoint.rollback()`](savepoint.rollback())*

## Syntax

```ts
savepoint.recommit(
    options?: RecommitOptions
): Promise<boolean>;
```

| Param    | Interfaces | Description   |
| :------- | :--------- | :------------ |
| `options?` | [`RecommitOptions`](#-commitoptions) | Optional extra parameters for the operation. |

### └ *`RecommitOptions`*

```ts
type RecommitOptions = {
    desc?: string;
    ref?: string;
};
```

| Param    | Interfaces | Description   |
| :------- | :------------ | :------------ |
| `desc?` | - | An optional string description of the commit operation. |
| `ref?` | - | An optional means of identification of the commit operator for audit purposes. Can be any agreed-upon identifier; e.g. email, some username or profile URL, etc. Defaults to the global `ClientOptions.commitRef`. *(See ➞ [ClientOptions](Client-API#-clientoptions))* |

## Usage

Create savepoints:

```js
// Perform a DDL operation and obtain savepoint (1)
const savepoint1 = await client.createDatabase(
    {
        name: 'database_1',
        tables: [{
            name: 'table_1',
            columns: [],
        }]
    },
    { returning: 'savepoint' }
);
// Perform a DDL operation and obtain savepoint (2)
const savepoint2 = await client.database('database_1').createTable(
    {
        name: 'table_2',
        columns: [],
    },
    { returning: 'savepoint' }
);
```

Rollback all changes (latest-first):

```js
// Rollback to version 1 (drops table)
await savepoint2.rollback({
    desc: 'Changes no more necessary'
});
// Rollback to version 0 (drops database)
await savepoint1.rollback({
    desc: 'Changes no more necessary'
});
```

Recommit all changes (oldest-first):

```js
// Rollback to version 1 (recreates database)
await savepoint1.recommit({
    desc: 'Changes necessary again'
});
// Rollback to version 0 (recreates table)
await savepoint2.recommit({
    desc: 'Changes necessary again'
});
```
