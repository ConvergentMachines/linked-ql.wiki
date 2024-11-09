Get the list of databases.

## Syntax

```ts
client.databases(): Promise<Array<string>>;
```

## Return Value

+ `Array`: An array of database names

## Usage

Available databases:

```js
const databases = await client.databases();
```
