> *[DOCS](Home) • [API](API) • [Client API](Client-API)*

-------------------

Get the list of databases.

## Syntax

```ts
client.databases(): Promise<Array<string>>;
```

## Usage

Get the list of databases:

```js
const databases = await client.databases();
console.log(databases); // ['database_1', 'database_2']
```
