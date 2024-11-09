Linked QL supports a few JSON-like syntaxes for modelling structure.

| Syntax | Equivalent Function (Postgres) | Equivalent Function (MySQL) |
| :---: | :---: | :---: |
| `{ expr1, expr2 AS key, ... }` | `JSON_BUILD_OBJECT()` | `JSON_OBJECT()` |
| `[ expr1, expr2 ]` | `JSON_BUILD_ARRAY()` | `JSON_ARRAY()` |
| `expr1[]` | `JSON_AGG()` | `JSON_ARRAYAGG()` |

## Example 1:

*Select fields in both object and array forms*

```js
// Object and array sugars
const result = await client.query(
    `SELECT
        name,
        email,
        { email, phone AS mobile } AS contact1,
        [ email, phone ] AS contact2
    FROM users`
);
console.log(result);
```

> <details><summary>Console</summary>
>
> ```js
> [
>     {
>         name: 'John Doe',
>         contact1: {
>             email: 'johndoed@example.com',
>             mobile: '(555) 123-4567'
>         },
>         contact2: [ 'johndoed@example.com', '(555) 123-4567' ]
>     },
>     {
>         name: 'Alice Blue',
>         contact1: {
>             email: 'aliceblue@example.com',
>             mobile: '(888) 123-4567'
>         },
>         contact2: [ 'aliceblue@example.com', '(888) 123-4567' ]
>     }
> ]
> ```
> 
> </details>

## Example 2:

*Select an aggregate of a column*

```js
// Aggregation sugar
const result = await client.query(
    `SELECT
        email[] as emails
    FROM users`
);
console.log(result);
```

> <details><summary>Console</summary>
>
> ```js
> [
>     {
>         emails: [
>            'jd@example.com',
>            'ab@example.com'
>         ]
>     }
> ]
> ```
> 
> </details>
