Get the list of tables.

## Syntax

```ts
database.tables(): Promise<Array<string>>;
```

## Return Value

+ `Array`: An array of table names

## Usage

Available tables:

```js
const tables = await database.tables();
```
