> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Client API](Client-API)*

-------------------

Obtain a `Database` instance.

## Syntax

```ts
client.database(name): Database;
```

| Param    | Interfaces | Description   |
| :------- | :-------- | :------------ |
| `name`   | - | A database name. |

| Interface | Description   |
| :------------ | :------------ |
| [Database](Database-API) | The requested `Database` instance. |

## Usage

Obtain a `Database` instance:

```js
const database = client.database('database_1');
```
