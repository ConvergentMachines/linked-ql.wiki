> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Savepoint API](Savepoint-API)*

-------------------

Get the *rollback* or *recommit* SQL for preview.

## Syntax

```ts
savepoint.reverseSQL(): string;
```

## Usage

Given the following operation:

```js
// Name change
const savepoint = await client.alterDatabase(
    'database_1',
    (schema) => schema.name('database_1_new'),
    { returning: 'savepoint' }
);
```

Get the *rollback* SQL preview:

```js
console.log(savepoint.reverseSQL());
```

> <details open><summary>Console</summary>
> 
> ```sql
> ALTER SCHEMA database_1_new RENAME TO database_1
> ```
> 
> </details>

Given the following rollback:

```js
const savepoint = await savepoint.rollback();
```

Get the *recommit* SQL preview:

```js
console.log(savepoint.reverseSQL());
```

> <details open><summary>Console</summary>
> 
> ```sql
> ALTER SCHEMA database_1 RENAME TO database_1_new
> ```
> 
> </details>
