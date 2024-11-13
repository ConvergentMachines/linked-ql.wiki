> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [Concepts](Concepts)*

-------------------

⚡️ *Evolve schemas—CREATE, ALTER, DROP—on top of a powerful versioning system!*

Linked QL comes to your database with a powerful database versioning system—combined with a nifty rollback (and rollforward) mechanism—that addresses a notoriously complex and error-prone exercise in SQL: schema evolution! Whereas the industry practice is to manually manage past states using migration files, Linked QL gives you the concept of Automatic Schema Savepoints and Rollbacks!

Here, you alter your schema and get back a reference to a "savepoint" automatically created for you:

```js
// Alter schema and obtain savepoint
const savepoint = await client.query(
    `CREATE TABLE public.users (
        id int,
        name varchar
    )
    RETURNING SAVEPOINT`,
    { desc: 'Create users table' }
);
```

or done another way:

```js
const savepoint = await client.database('public').savepoint();
```

Either way, you get a piece of a magic wand tool right in your hands!

Included are a couple important details about the referenced point in time:

```js
console.log(savepoint.versionTag()); // 1
console.log(savepoint.commitDesc()); // Create users table
console.log(savepoint.commitDate()); // 2024-07-17T22:40:56.786Z
```

> More details in the [Savepoint API](Savepoint-API).

Next are a pair of methods that let's you roll back—and again roll forward—your db to this point in time! 

A rollback operates on the schema snapshot captured in the savepoint and reverses all changes:

+ this to preview:

    ```js
    // SQL
    console.log(savepoint.reverseSQL());
    // "DROP TABLE public.users CASCADE"
    ```

+ this to execute:

    ```js
    // Execute rollback (drops "users" table)
    await savepoint.rollback({
        desc: 'Users table unnecessary'
    });
    ```

A rollforward operates on the same snapshot and recommits the exact original changes:

+ this to preview:

    ```js
    // SQL
    console.log(savepoint.reverseSQL());
    // "CREATE TABLE public.users (...)"
    ```

+ this to execute:

    ```js
    // Execute recommit (recreates "users" table)
    await savepoint.recommit({
        desc: 'Users table necessary again'
    });
    ```

And you can roll all the way back—or forward—to a point in time:

```js
// Rollback to a point
let savepoint;
while((savepoint = await client.database('public').savepoint()) && savepoint.versionTag() > 3) {
    await savepoint.rollback({
        desc: 'These changes are no more necessary'
    });
}
```

```js
// Rollforward to a point
let savepoint;
while((savepoint = await client.database('public').savepoint({ lookAhead: true })) && savepoint.versionTag() <= 5) {
    await savepoint.recommit({
        desc: 'These changes are necessary again'
    });
}
```

See Linked QL [Migrations](Migrations) to see how versioning works in migrations.

## Disabling Auto-Savepoints

You can configure Linked DB to not create auto-savepoints on a database. Simply set the `auto_savepoints` config to `0`:

```js
const linkedDB = await client.linkedDB();
await linkedDB.config('auto_savepoints', 0);
```

> [!IMPORTANT]
>
> Note that on re-enabling auto-savepoints, exisiting histories will be cleared.

<!--
Meanwhile, your schema histories now live as a core part of your database—in the metadata family! them queryable, analyzable, and even visualizable, just as regular data! Plus, the DB now essentially becomes the absolute source of truth for both itself and its client applications!_

persistence is a key differentiator between traditional SQL savepoints and LinkedQL’s schema savepoints.

In SQL, savepoints are ephemeral and exist only within a transaction’s lifecycle. Once you commit or fully roll back a transaction, the savepoints are gone, as they’re only intended to provide temporary rollbacks within a transaction's scope.

In LinkedQL, however, schema savepoints are persistent:

They maintain a historical log of schema versions, which can be queried and analyzed beyond the scope of any single transaction.
They allow rollbacks and roll-forwards to specific points in schema history, functioning almost like a schema-level version control system.
So, while SQL savepoints are transaction-specific, LinkedQL’s schema savepoints provide long-term versioning and historical tracking, letting developers work with the database schema’s evolution over time. This persistent nature also enhances collaboration, as schema changes can be audited, compared, and potentially synchronized across environments (like development and production).

This persistence gives LinkedQL’s savepoints a broader applicability and flexibility for schema management, making it a distinct feature in the database ecosystem.
-->