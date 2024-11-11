> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API)*

-------------------

*Table* is the API for table-level operations. This object is obtained via [`database.table()`](#databasetable)

<details><summary>See content</summary>

+ [`table.name`](#tablename)
+ [`table.count()`](#tablecount)
+ [`table.select()`](#tableselect)
+ [`table.insert()`](#tableinsert)
+ [`table.upsert()`](#tableupsert)
+ [`table.update()`](#tableupdate)
+ [`table.delete()`](#tabledelete)
+ [`table.schema()`](#tableschema)

</details>

## `table.name`:

<details><summary>
The name associated with the <i>Table</i> instance.
<pre><code>table.name: (string, <i>readonly</i>)</code></pre></summary>

⚽️ Usage:

```js
const table = client.database('test_db').table('table_1');
console.log(table.name); // table_1
```

</details>

## `table.count()`:

<details><summary>
Count total entries in table.
<pre><code>table.count(): Promise&lt;number&gt;</code></pre></summary>

⚙️ Spec:

+ Return value: number.

⚽️ Usage:

Same signature as `table.select()` but for performing a *count* query.

```js
const rowCount = await table.count();
```

```js
// Number of rows where column_1 isn't null
const rowCount = await table.count(['column_1']);
```

```js
// Number of rows where column_1 isn't null and the extra conditions are also satisfied
const rowCount = await table.count(['column_1'], { where: { col1: 'val1' } });
```

```js
// Number of rows where conditions are satisfied
const rowCount = await table.count({ where: { col1: 'val1' } });
```

</details>

## `table.select()`:

<details><summary>
Dynamically run a <code>SELECT</code> query.
<pre><code>table.select(fields?: (string | Function)[] = *, modifiers?: object | Function | number | true): Promise&lt;Array&lt;object&gt; | object&gt;</code></pre>

<pre><code>table.select(modifiers?: object | Function | number | true): Promise&lt;Array&lt;object&gt; | object&gt;</code></pre></summary>

⚙️ Spec:

+ `fields` ((string | Function)[] = *, *optional*): an array of fields to select. (A field being either a column name string, or a function that recieves a new *Field* builder with which to build an expression.)
+ `modifiers` (object | Function | number | true, *optional*): additional query modifiers. If a number, then the query's LIMIT clause implied. If a function, then a callback function implied to recieve the underlying query builder. If an object, then an object with any of the following properties:
    + `where` (string | number | object | Function, *optional*): the query's WHERE clause. If a string or number, a condition over primary key column implied. (With the primary key column name automatically figured.) If an object, an object of column name/column value conditions implied. If a function, a callback function implied to recieve the underlying *Condition* builder. If the value `true`, all records implied. Defaults to `true`.
    + `limit` (number, *optional*): the query's LIMIT clause.
+ Return value: an array (the result set) for a multi-row SELECT operation (where `modifiers.where` isn't string or number), but an object for a single-row SELECT operation (where `modifiers.where` is string or number).

⚽️ Usage:

```js
// Select all fields (*) from all records
const result = await table.select();
```

```js
// Select specified fields and limit to 4 records
const result = await table.select(['first_name', 'last_name', 'email'], 4);
```

```js
// Select first 4 records, ommiting fields (implying all fields)
const result = await table.select(4);
```

```js
// Select record with primary key of 1. (This time returning single result object.)
const result = await table.select({ where: 1 });
```

```js
// Select record by some column name/column value conditions
const result = await table.select({ where: { first_name: 'John', last_name: 'Doe' } });
```

</details>

## `table.insert()`:

<details><summary>
Dynamically run an <code>INSERT</code> operation. (With automatic parameter binding.)
<pre><code>table.insert(payload: object | object[], modifiers?: object | Function): Promise&lt;Array&lt;object&gt; | object | number&gt;</code></pre>
<pre><code>table.insert(columns: string[], values: any[][], modifiers?: object | Function): Promise&lt;Array&lt;object&gt; | object | number&gt;</code></pre></summary>

⚙️ Spec:

+ `payload` (object | object[]): an object denoting a single entry, or an array of said objects denoting multiple entries. (An entry having the general form: `{ [key: string]: string | number | boolean | null | Date | object | any[] }` where arrays and objects as values are automatically JSON-stringified.)
+ `columns` (string[]): just column names (as against the key/value `payload` in the first call pattern).
+ `values` (any[][]): a two-dimensional array of just values (as against the key/value `payload` in the first call pattern), denoting multiple entries.
+ `modifiers` (object | Function, *optional*): additional modifiers for the query. If a function, then a callback function implied to recieve the underlying query builder. If an object, then an object with any of the following properties:
    + `returning` ((string | Function)[], *optional*): a list of fields, corresponding to a [select list](#tableselect), specifying values to be returned from the just inserted row. (Equivalent to Postgres' [RETURNING clause](https://www.postgresql.org/docs/current/dml-returning.html), but supported for other DB kinds in Linked QL.)
+ Return value: where no `modifiers.returning` is specified, a number indicating number of rows processed by the query, otherwise an array (the result set) for a multi-row INSERT operation (where `payload` isn't an object), but an object for a single-row INSERT operation (where `payload` is an object is specified).

⚽️ Usage:

```js
// Insert single entry
await table.insert({ first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'});
```

```js
// Insert multiple entries
await table.insert([
    { first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'},
    { first_name: 'James', last_name: 'Clerk', email: 'jamesclerk@example.com'},
]);
```

```js
// Insert multiple entries another way
await table.insert(['first_name', 'last_name', 'email'], [
    ['John', 'Doe', 'johndoe@example.com'],
    ['James', 'Clerk', 'jamesclerk@example.com'],
]);
```

```js
// Insert single entry, obtaining inserted row - limited to just the "id" column
const insertedRows = await table.insert({ first_name: 'John', last_name: 'Doe', email: 'johndoe@example.com'}, { returning: ['id'] });
```

</details>

## `table.upsert()`:

<details><summary>
Dynamically run an <code>UPSERT</code> operation. (With automatic parameter binding.)
<pre><code>table.upsert(payload: object | object[], returnList?: (string | Function)[]): Promise&lt;Array&lt;object&gt; | object | number&gt;</code></pre>
<pre><code>table.upsert(columns: string[], values: any[][], returnList?: (string | Function)[]): Promise&lt;Array&lt;object&gt; | object | number&gt;</code></pre></summary>

⚙️ Spec:

+ `payload` (object | object[]): as described in [`insert()`](#tableinsert).
+ `columns` (string[]): as described in [`insert()`](#tableinsert).
+ `values` (any[][]): as described in [`insert()`](#tableinsert).
+ `modifiers` (object | Function, *optional*): as described in [`insert()`](#tableinsert).
+ Return value: as described in [`insert()`](#tableinsert).

⚽️ Usage:

An `UPSERT` operation is an `INSERT` operation that automatically converts to an `UPDATE` operation where given record already exists. API usage is same as [`insert()`](#tableinsert) but as `upsert()`.

</details>

## `table.update()`:

<details><summary>
Dynamically run an <code>UPDATE</code> operation. (With automatic parameter binding.)
<pre><code>table.update(payload: object, modifiers: object | Function | number | true): Promise&lt;Array&lt;object&gt; | object | number&gt;</code></pre></summary>

⚙️ Spec:

+ `payload` (object): an object having the general form: `{ [key: string]: string | number | boolean | null | Date | object | any[] }` where arrays and objects as values are automatically JSON-stringified.
+ `modifiers` (object | Function | number | true): as described in [`select()`](#tableselect) including any of the following properties:
    + `returning` ((string | Function)[], *optional*): as described in [`insert()`](#tableinsert)
+ Return value: where `modifiers.returning` clause is specified, a number indicating number of rows processed by the query, otherwise an array (the result set) for a multi-row UPDATE operation (where `modifiers.where` isn't string or number), but an object for a single-row UPDATE operation (where `modifiers.where` is string or number).

⚽️ Usage:

```js
// Update the record having primary key value of 4
await table.update({ first_name: 'John', last_name: 'Doe' }, { where: 4 });
```

```js
// Update the record having specified email value, obtaining the updated rows
const updatedRows = await table.update({ first_name: 'John', last_name: 'Doe' }, { where: { email: 'johndoe@example.com' }, returning: ['*'] });
```

```js
// Update all records
await table.update({ updated_at: new Date }, { where: true });
```
</details>

## `table.delete()`:

<details><summary>
Dynamically run a <code>DELETE</code> operation. (With automatic parameter binding.)
<pre><code>table.delete(modifiers: object | Function | number | true): Promise&lt;Array&lt;object&gt; | object | number&gt;</code></pre></summary>

⚙️ Spec:

+ `modifiers` (object | Function | number | true): as described in [`select()`](#tableselect) including any of the following properties:
    + `returning` ((string | Function)[], *optional*): as described in [`insert()`](#tableinsert)
+ Return value: where `modifiers.returning` clause is specified, a number indicating number of rows processed by the query, otherwise an array (the result set) for a multi-row DELETE operation (where `modifiers.where` isn't string or number), but an object for a single-row DELETE operation (where `modifiers.where` is string or number).

⚽️ Usage:

```js
// Delete the record having primary key value of 4
await table.delete({ where: 4 });
```

```js
// Delete the record having specified email, obtaining the deleted row
const deletedRow = await table.delete({ where: { email: 'johndoe@example.com' } });
```

```js
// Delete all records
await table.delete(true);
```
</details>

## `table.schema()`:

<details><summary>
Get the schema structure for a table. (From <code>v0.12.0</code>)
<pre><code>table.schema(): Promise&lt;TableSchemaAPI&gt;</code></pre></summary>

⚙️ Spec:

+ Return value: a [`TableSchemaAPI`](#the-tableschemaapi-api) instance; the requested schema.

⚽️ Usage:

```js
const schema = await table.schema();
console.log(schema.name());
console.log(schema.columns());
```

</details>
