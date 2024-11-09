Linked QL supports a few JSON-like syntaxes for modelling structure.

## Example 1:

```js
// Object and array sugars
const result = await client.query(
    `SELECT
        name,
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
>         emails: ['jd@example.com', 'ab@example.com']
>     }
> ]
> ```
> 
> </details>
