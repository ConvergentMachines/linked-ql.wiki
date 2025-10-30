
# Entry Points

<div align="center">

|  |  |
|:---|:---|
| **Dialects & Clients** | [PostgreSQL](#11--postgresql) • [MySQL](#12--mysql) • [MariaDB](#13--mariadb) • [FlashQL](#14--flashql) |
| **Query Interface** | [client.query()](#21--clientquery) • [Result](#22--result) |

</div>

## ` 1 |` Dialects & Clients

Below are the corresponding clients for the supported dialects. The PostgreSQL, MySQL, and MariaDB clients are each an extension of their respective native connector; each accepting the same *init* options as those.

FlashQL is a standalone SQL engine and speaks both dialects.

### `1.1 |` PostgreSQL

Use as a drop-in replacement for [`node-postgres`](https://www.npmjs.com/package/pg). 
(Speaks native `PostgreSQL`)

```js
// Import from the "pg" namespace
import { PGClient } from '@linked-db/linked-ql/pg';

// Initialize and connect
const client = new PGClient({
  // Same init options as node-postgres's
  host: 'localhost', 
  port: 5432,
  // Whether to run on: pg.Pool or pg.Client
  poolMode: true | false, // default: false, pg.Client
});
await client.connect();
```

```js
// Run postgres-specific query
const res = await client.query('SELECT 1::text AS result');
console.log(res.rows); // [{ result: '1' }]
```

```js
// Close connections and free resources
await client.disconnect();
```

### `1.2 |` MySQL

Use in place of [`mysql2`](https://www.npmjs.com/package/mysql2). 
(Speaks native `MySQL`)

```js
// Import from the "mysql" namespace
import { MySQLClient } from '@linked-db/linked-ql/mysql';

// Initialize and connect
const client = new MySQLClient({
  // Same init options as mysql2's
  host: 'localhost', 
  port: 3306,
  // Whether to run on: mysql.createPool() or mysql.createConnection()
  poolMode: true | false, // default: false, mysql.createConnection()
});
await client.connect();
```

```js
// Run mysql-specific query
const res = await client.query('SELECT 1 AS `result`');
console.log(res.rows); // [{ result: 1 }]
```

```js
// Close connections and free resources
await client.disconnect();
```

### `1.3 |` MariaDB

Use in place of [`mariadb`](https://www.npmjs.com/package/mariadb). 
(Speaks native `MySQL/MariaDB`)

```js
// Import from the "mariadb" namespace
import { MariaDBClient } from '@linked-db/linked-ql/mariadb';

// Initialize and connect
const client = new MariaDBClient({
  // Same init options as mariadb's
  // always runs on mariadb.createPool()
  host: 'localhost', 
  port: 3306,
});
await client.connect();
```

```js
// Run mysql-specific query
const res = await client.query('SELECT 1 AS `result`');
console.log(res.rows); // [{ result: 1 }]
```

```js
// Close connections and free resources
await client.disconnect();
```

### `1.4 |` FlashQL

Use in place of [`SQLite`](https://sqlite.org/)/[`PGLite`](https://pglite.dev/). 
(Speaks both `PostgreSQL` and `MySQL`)

```js
// Import from the "flash" namespace
import { FlashClient } from '@linked-db/linked-ql/flash';

// Initialize and connect
const client = new FlashClient();
await client.connect();
```

```js
// Run postgres-specific query - by default: { dialect: 'postgres' }
const res = await client.query('SELECT 1::text AS result');
console.log(res.rows); // [{ result: '1' }]

// Run mysql-specific query - using { dialect: 'mysql' }
const res = await client.query('SELECT 1 AS `result`', { dialect: 'mysql' });
console.log(res.rows); // [{ result: 1 }]
```

```js
// Free resources
await client.disconnect();
```

## ` 2 |` Query Interface

LinkedQL offers a **unified** query interface across all dialects and clients.

### `2.1 |` `client.query()`

The primary query API. 
(Supports multiple input shapes for flexibility.)

```js
// String query only
const result = await client.query('SELECT * FROM users');

// Query with parameters array
const result = await client.query('SELECT * FROM users WHERE active = $1', [true]);
```

```js
// Query with parameters and options
const result = await client.query(
  'SELECT * FROM users WHERE created_at > $1',
  [new Date('2024-01-01')],
  { live: true }
);

// Query with parameters via options.values
const result = await client.query('SELECT * FROM users WHERE name = $1', { values: ['John'], /* other options*/ });
```

### `2.2 |` `Result`

The `result` object. 
(Exposes `.rows`, `.rowCount` (alias `.affectedRows`))

```js
// result.rows
const result = await client.query('SELECT id, name, email FROM users');
console.log(result.rows);     // [{ id: 1, name: 'John', email: 'john@example.com' }]

// Note that ".rowCount" is not applicable to this kind of query and always returns 0
console.log(result.rowCount); // 0
```

```js
// result.rows
const result = await client.query('INSERT INTO users (name) VALUES ($1) RETURNING *', ['Alice']);
console.log(result.rows);     // [{ id: 2, name: 'Alice', email: null }]

// Note that ".rowCount" is not applicable to this kind of query and always returns 0
console.log(result.rowCount); // 0
```
```js
// result.rowCount
const result = await client.query('INSERT INTO users (name) VALUES ($1)', ['Alice']);
console.log(result.rowCount); // 1 

// Note that ".rowCount" is not applicable to this kind of query and always returns an empty array
console.log(result.rows); // []
```
