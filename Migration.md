> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [Features](Features)*

-------------------

As against the conventional script-based migrations approach, Linked QL follows a diff-based approach that lets you manage your entire DB structure <ins>declaratively</ins> out of a single `schema.json` (or `schema.yml`) file!

## How It Works

A `schema.json` file has the general form:

```js
[
    {
        // Database name
        "name": "database_1",
        // List of tables
        "tables": []
    },
    {
        // Database name
        "name": "database_2",
        // List of tables
        "tables": []
    }
]
```

If you had the above somewhere in your application, say at `./database/schema.json`, Linked QL would help keep it in sync both ways with your database:

+ you add or remove a database object or table object or column object... and it is automatically reflected in your DB structure at the click of a command: [`linkedql commit`](LinkedQL-Commit)
+ other people make changes to the same DB from their codebase... and it is automatically reflected in your local copy at your next `git pull`, or at the click of a command: [`linkedql refresh`](LinkedQL-Refresh)

You gain it in operational simplicity! No need to maintain a growing list of migration files or manually write your DDL commands and their corresponding rollback commands.

## To Setup

First, make a directory within your application for database concerns. Linked QL will look in `./database` by default, but you are able to point Linked QL to your custom location when running Linked QL commands.

Next, have a `driver.js` file in that directory that has a *default export* function that returns a Linked QL instance. This will be imported and used by Linked QL to interact with your database. This could look something like:

```js
import pg from 'pg';
import { SQLClient } from '@linked-db/linked-ql/sql';

export default async function() {
    const pgClient = new pg.Client({
        host: 'localhost',
        port: 5432,
    });
    await pgClient.connect();
    const client = new SQLClient(pgClient, { dialect: 'postgres' });
    return client;
}
```

Now, have your DB structure defined in a `schema.json` (or `schema.yml`) file in that directory. (Use the above `schema.json` file as a guide.)

## To Operate

Simply edit your schema file in-place: add new objects, drop existsing ones, or modify existsing objects in-place to their smallest detail/attribute.

> <details><summary>See an extensive example</summary>
> 
> ```js
> [
>     {
>         // string - required
>         "name": "database_1",
>         // TableSchemaSpec[]
>         "tables": [
>             {
>                 // string - required
>                 "name": "users",
>                 // ColumnSchemaSpec[] - required
>                 "columns": [
>                     {
>                         // string - required
>                         "name": "id",
>                         // string or array like ["int",3] - required
>                         "type": "int",
>                         // boolean or PrimaryKeySchemaSpec
>                         "primaryKey": true,
>                         // boolean or IdentityConstraintSchemaSpec
>                         "identity": true
>                     },
>                     {
>                         // string - required
>                         "name": "first_name",
>                         // array or string like "varchar" - required
>                         "type": ["varchar", 101]
>                     },
>                     {
>                         // string - required
>                         "name": "last_name",
>                         // array or string like "varchar" - required
>                         "type": ["varchar", 101]
>                     },
>                     {
>                         // string - required
>                         "name": "full_name",
>                         // array or string like "varchar" - required
>                         "type": ["varchar", 101],
>                         // string or ExpressionConstraintSchemaSpec
>                         "expression": { "join": ["first_name", " ", "last_name"]}
>                     },
>                     {
>                         // string - required
>                         "name": "email",
>                         // array or string like "varchar" - required
>                         "type": ["varchar", 50],
>                         // boolean or UniqueKeySchemaSpec
>                         "uniqueKey": true,
>                         // boolean
>                         "notNull": true,
>                         // string or CheckConstraintSchemaSpec
>                         "check": { "expr": { "matches": ["email", "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$"] } }
>                     },
>                     {
>                         // string - required
>                         "name": "parent",
>                         // string or array like ["int",3] - required
>                         "type": "int",
>                         // boolean
>                         "notNull": true,
>                         // ForeignKeySchemaSpec
>                         "foreignKey": {
>                             // string or string[] like ["database_2", "users"] - required
>                             "targetTable": "users",
>                             // string[] - required
>                             "targetColumns": ["id"],
>                             // string
>                             "matchRule": "full",
>                             // string or object like { rule: "cascade", columns: ["col1"] }
>                             "updateRule": "cascade",
>                             // string or object like { rule: "restrict", columns: ["col1"] }
>                             "deleteRule": "restrict"
>                         }
>                     }
>                 ],
>                 // TableConstraintSchemaType[]
>                 "constraints": [
>                     {
>                         // string - required
>                         "type": "PRIMARY_KEY",
>                         // string[] - required
>                         "columns": ["id_2"],
>                     },
>                     {
>                         // string - required
>                         "type": "FOREIGN_KEY",
>                         // string[] - required
>                         "columns": ["parent_2"],
>                         // string or string[] like ["database_2", "users"] - required
>                         "targetTable": "users",
>                         // string[] - required
>                         "targetColumns": ["id"],
>                         // string
>                         "matchRule": "full",
>                         // string or object like { rule: "cascade", columns: ["col1"] }
>                         "updateRule": "cascade",
>                         // string or object like { rule: "restrict", columns: ["col1"] }
>                         "deleteRule": "restrict"
>                     },
>                     {
>                         // string - required
>                         "type": "UNIQUE_KEY",
>                         // string
>                         "name": "constraint_name",
>                         // string[] - required
>                         "columns": ["parent", "full_name"]
>                     },
>                     {
>                         // string - required
>                         "type": "CHECK",
>                         // string - required
>                         "expr": { "matches": ["email", "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$"] }
>                     }
>                 ],
>                 // IndexSchemaSpec[]
>                 "indexes": [
>                     {
>                         // string - required
>                         "type": "FULLTEXT",
>                         // string[] - required
>                         "columns": ["full_name"]
>                     },
>                     {
>                         // string - required
>                         "type": "SPATIAL",
>                         // string[] - required
>                         "columns": ["full_name"]
>                     }
>                 ]
>             }
>         ]
>     },
>     {
>         // string - required
>         "name": "database_2",
>         // TableSchemaSpec[]
>         "tables": []
>     }
> ]
> ```
> 
> </details>

To rename a database or table or column or constraint or index, use a temporary attribute (called a diff tag) to specify the new name: `$name`, while leaving the old name in place:

```js
{
    "name": "database_1",
    "$name": "new_database_1"
}
```

Old names are needed in-place as a means of identification when diffing against your active DB schema. The temporary diff tag (`$name`) is automatically removed after new name has been picked up by Linked QL during migration.

On having made changes:

+ Use [`linkedql commit`](LinkedQL-Commit) to walk through your staged local changes and interactively perform a commit against your database.
+ Use [`linkedql rollback`](LinkedQL-Rollback) to walk through the latest savepoint at each database and interactively perform a rollback operation.
+ Use [`linkedql rollforward`](LinkedQL-Rollforward) to walk through the latest savepoint at each database and interactively perform a roll forward operation.

Details of these commands and others are in the [CLI](CLI) area.

Notice that Linked QL automatically adds a version number to each database schema in your local schema file after running any of the above commands:

```js
[
    {
        // Database name
        "name": "database_1",
        // Version tag automatically managed by Linked QL
        "version": 2,
        // List of tables
        "tables": []
    },
    {
        // Database name
        "name": "database_2",
        // Version tag automatically managed by Linked QL
        "version": 7,
        // List of tables
        "tables": []
    }
]
```

## To Deploy

If you have your production database separate from the default database that you directly commit to:

+ Use [`linkedql replicate`](LinkedQL-Replicate) to replicate all changes in your development database in your production database. (See [`linkedql replicate`](LinkedQL-Replicate) for details.)

