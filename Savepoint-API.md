> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API)*

-------------------

*Savepoint* is the object representation of a database's savepoint. This object is obtained either via [`database.savepoint()`](#databasesavepoint) or via a `CREATE`, `ALTER`, or `DROP` operation.

<details><summary>See content</summary>

+ [`savepoint.name()`](#savepointname)
+ [`savepoint.id()`](#savepointid)
+ [`savepoint.masterSavepoint()`](#savepointmastersavepoint)
+ [`savepoint.cascades()`](#savepointcascades)
+ [`savepoint.schema()`](#savepointschema)
+ [`savepoint.databaseTag()`](#savepointdatabasetag)
+ [`savepoint.versionTag()`](#savepointversiontag)
+ [`savepoint.versionTags()`](#savepointversiontags)
+ [`savepoint.versionUp()`](#savepointversionup)
+ [`savepoint.versionDown()`](#savepointversiondown)
+ [`savepoint.versionMax()`](#savepointversionmax)
+ [`savepoint.versionState()`](#savepointversionstate)
+ [`savepoint.commitDate()`](#savepointcommitdate)
+ [`savepoint.commitDesc()`](#savepointcommitdesc)
+ [`savepoint.commitRef()`](#savepointcommitref)
+ [`savepoint.commitPid()`](#savepointcommitpid)
+ [`savepoint.rollbackDate()`](#savepointrollbackdate)
+ [`savepoint.rollbackDesc()`](#savepointrollbackdesc)
+ [`savepoint.rollbackRef()`](#savepointrollbackref)
+ [`savepoint.rollbackPid()`](#savepointrollbackpid)
+ [`savepoint.restoreEffect()`](#savepointrestoreeffect)
+ [`savepoint.restorePreview()`](#savepointrestorepreview)
+ [`savepoint.isNextRestorePoint()`](#savepointisnextrestorepoint)
+ [`savepoint.rollback()`](#savepointrollback)
+ [`savepoint.recommit()`](#savepointrecommit)
+ [`savepoint.restore()`](#savepointrestore)
+ [`savepoint.jsonfy()`](#savepointjsonfy)
+ [`savepoint.querify()`](#savepointquerify)

</details>

## `savepoint.id`:

<details><summary>
The UUID associated with the savepoint.
<pre><code>savepoint.id: (UUID, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
const savepoint = await client.database('test_db').savepoint();
console.log(savepoint.id); // f740d66a-df5f-4a34-a281-8ef3ba6fe754
```

</details>

## `savepoint.databaseTag()`:

<details><summary>
The subject database's generic identifier that transcends name changes.
<pre><code>savepoint.databaseTag(): (string, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

Consider a database's generic identifier before and after a name change:

```js
// Before name change
const savepoint = await client.database('test_db').savepoint();
console.log(savepoint.databaseTag()); // db:18m6z
```

```js
// Name change
await client.alterDatabase('test_db', schema => schema.name('test_db_new'));
```

```js
// Now even after name change
const savepoint = await client.database('test_db_new').savepoint();
console.log(savepoint.databaseTag()); // db:18m6z
```

</details>

## `savepoint.versionTag()`:

<details><summary>
The savepoint's version tag.
<pre><code>savepoint.versionTag(): (number, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
// Version 1
const savepoint = await client.createDatabase({
    name: 'test_db',
    tables: [{
        name: 'test_tbl1',
        columns: [],
    }]
});
console.log(savepoint.versionTag()); // 1
```

```js
// Version 2
const savepoint = await client.database('test_db').createTable({
    name: 'test_tbl2',
    columns: [],
});
console.log(savepoint.versionTag()); // 2
```

```js
// Version 2 currently
const savepoint = await client.database('test_db').savepoint();
console.log(savepoint.versionTag()); // 2
```

</details>

## `savepoint.versionMax()`:

<details><summary>
The database's peak version regardless of its current rollback level.
<pre><code>savepoint.versionMax(): (number, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
const savepoint = await client.database('test_db').savepoint();
console.log(savepoint.versionTag()); // 2
console.log(savepoint.versionMax()); // 2
```

```js
await savepoint.rollback();
```

```js
const savepoint = await client.database('test_db').savepoint();
console.log(savepoint.versionTag()); // 1
console.log(savepoint.versionMax()); // 2
```

</details>

## `savepoint.commitDesc()`:

<details><summary>
The commitDesc() for the changes associated with the savepoint.
<pre><code>savepoint.commitDesc(): (string, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
const savepoint = await client.database('test_db').createTable({
    name: 'test_tbl2',
    columns: [],
}, { commitDesc(): 'Create test_tbl2' });
console.log(savepoint.commitDesc()); // Create test_tbl2
```

```js
const savepoint = await client.database('test_db').savepoint();
console.log(savepoint.commitDesc()); // Create test_tbl2
```

</details>

## `savepoint.commitDate()`:

<details><summary>
The savepoint's creation date.
<pre><code>savepoint.commitDate(): (Date, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
const savepoint = await client.database('test_db').savepoint();
console.log(savepoint.commitDate()); // 2024-07-20T15:31:06.096Z
```

</details>

## `savepoint.rollbackDate()`:

<details><summary>
The savepoint's rollback date.
<pre><code>savepoint.rollbackDate(): (Date, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
const savepoint = await client.database('test_db').createTable({
    name: 'test_tbl2',
    columns: [],
}, { commitDesc(): 'Create test_tbl2' });
console.log(savepoint.rollbackDate()); // null
```

```js
await savepoint.rollback();
console.log(savepoint.rollbackDate()); // 2024-07-20T15:31:06.096Z
```

```js
// Find the same savepoint with a forward lookup
const savepoint = await client.database('test_db').savepoint({ direction: 'forward' });
console.log(savepoint.rollbackDate()); // 2024-07-20T15:31:06.096Z
```

</details>

## `savepoint.restorePreview()`:

<details><summary>
A single-word summary of the effect that rolling back to this savepoint will have on subject DB.
<pre><code>savepoint.restorePreview(): (string, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

Will rolling back to given savepoint mean dropping or re-creating the subject database?:

For a create operation...

```js
const savepoint = await client.createDatabase('test_db', { descripton: 'Create db' });
```

Rolling back will mean dropping the DB:

```js
console.log(savepoint.descripton); // Create db
console.log(savepoint.restorePreview()); // DROP
```

```js
// Drop DB
console.log(savepoint.restorePreview()); // DROP
await savepoint.rollback();
```

Having rolled back, rolling forward will mean a re-creation of the DB:

```js
// Find the same savepoint with a forward lookup
const savepoint = await client.database('test_db').savepoint({ direction: 'forward' });
// Now rolling back will mean re-creating the DB
console.log(savepoint.descripton); // Create db
console.log(savepoint.restorePreview()); // CREATE
```

But note that table-level create/drop operations always only have an `ALTER` effect on parent DB:

```js
// Create table - which translates to a DB "alter" operation
const savepoint = await client.database('test_db').createTable({
    name: 'test_tbl2',
    columns: [],
}, { commitDesc(): 'Create test_tbl2' });
// Rolling back will mean dropping the table - which will still translate to a DB "alter" operation
console.log(savepoint.descripton); // Create test_tbl2
console.log(savepoint.restorePreview()); // ALTER
```

```js
// Drop DB
await savepoint.rollback();
console.log(savepoint.restorePreview()); // ALTER
```

```js
// Find the same savepoint with a forward lookup
const savepoint = await client.database('test_db').savepoint({ direction: 'forward' });
// Now rolling back will mean re-creating the table - which will still translate to a DB "alter" operation
console.log(savepoint.descripton); // Create test_tbl2
console.log(savepoint.restorePreview()); // ALTER
```

</details>

## `savepoint.rollbackQuery`:

<details><summary>
A query preview of the rollback.
<pre><code>savepoint.rollbackQuery: ({ toString(): string }, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

You get a query instance that is *toString()able*:

For a create operation...

```js
const savepoint = await client.createDatabase('test_db', { descripton: 'Create db' });
```

Rolling back will mean dropping the DB:

```js
console.log(savepoint.rollbackQuery.toString()); // DROP SCHEMA test_db CASCADE
```

</details>

## `savepoint.isNextRestorePoint()`:

<details><summary>
Check if the savepoint is the next actual <i>point in time</i> for the database.
<pre><code>savepoint.isNextRestorePoint(): Promise&lt;boolean&gt;</code></pre></summary>

⚙️ Spec:

+ Return value: boolean.

⚽️ Usage:

For a new operation, that would be true:

```js
const dbCreationSavepoint = await client.createDatabase('test_db');
console.log(await dbCreationSavepoint.isNextRestorePoint()); // true
```

But after having performed more operations, that wouldn't be:

```js
const tblCreationSavepoint = await client.database('test_db').createTable({
    name: 'test_tbl',
    columns: [{
        name: 'id',
        type: 'int'
    }]
});
console.log(await tblCreationSavepoint.isNextRestorePoint()); // true
console.log(await dbCreationSavepoint.isNextRestorePoint()); // false
```

Rollback table creation and test `dbCreationSavepoint`'s position again:

```js
await tblCreationSavepoint.rollback();
console.log(await tblCreationSavepoint.isNextRestorePoint()); // false
console.log(await dbCreationSavepoint.isNextRestorePoint()); // true
```

</details>

## `savepoint.rollback()`:

<details><summary>
Rollback all changes associated with given savepoint.
<pre><code>savepoint.rollback(): Promise&lt;boolean&gt;</code></pre></summary>

⚙️ Spec:

+ Return value: boolean.

⚽️ Usage:

Create database and rollback:

```js
// Create DB
const savepoint = await client.createDatabase('test_db', { descripton: 'Create db' });
// Roll back - which means drop the DB
await savepoint.rollback();
```

Undo the rollback; i.e. roll forward:

```js
// Find the same savepoint with a forward lookup
const savepoint = await client.database('test_db').savepoint({ direction: 'forward' });
// Roll back - which means re-create the DB
await savepoint.rollback();
```

</details>

## `savepoint.jsonfy()`:

<details><summary>
Get a plain object representation of the savepoint.
<pre><code>savepoint.jsonfy(): object</code></pre></summary>

⚙️ Spec:

+ Return value: an object of the form `{ id: string, name: string, databaseTag(): string, versionTag(): number, versionMax(): number, cursor: string, commitDesc(): string, commitDate(): Date, rollbackDate(): Date | null }`.

⚽️ Usage:

```js
const savepoint = await client.createDatabase('test_db', { descripton: 'Create db' });
console.log(savepoint.jsonfy());
```

</details>

## `savepoint.schema()`:

<details><summary>
Get the subject DB's schema snapshot at this point in time.
<pre><code>savepoint.schema(): object</code></pre></summary>

⚙️ Spec:

+ Return value: an object corresponding to `DatabaseSchemaSpec` *(in [schema.json](https://github.com/linked-db/linked-ql#schemajson))*.

⚽️ Usage:

```js
const savepoint = await client.database('test_db').createTable({
    name: 'test_tbl',
    columns: [{
        name: 'id',
        type: 'int'
    }]
});
console.log(savepoint.schema());
```

```js
const savepoint = await client.database('test_db').savepoint();
await savepoint.schema();
```

</details>

## `savepoint.name()`:

<details><summary>
Get the subject database's name.
<pre><code>savepoint.name(postRollback?: boolean): string</code></pre></summary>

⚙️ Spec:

+ `postRollback` (boolean, *optional*): in case a name change was captured in the savepoint, whether to return the database's post-rollback name. Otherwise the database's active, pre-rollback name is returned.
+ Return value: the database name.

⚽️ Usage:

```js
// Name change
const savepoint = await client.alterDatabase('test_db', schema => schema.name('test_db_new'));
// The database's active, pre-rollback name
console.log(savepoint.name()); // test_db_new
// The database's post-rollback name
console.log(savepoint.name(true)); // test_db
```

</details>
