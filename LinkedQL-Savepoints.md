> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [CLI](CLI)*

-------------------

## Command: `linkedql savepoints`

*View all latest savepoints across databases.*

What it does: displays a table of the latest savepoints across databases.

### Usage

```cmd
npx linkedql savepoints
```

Use the `--select` flag to explicitly list schemas to display:

```cmd
npx linkedql savepoints --select=database_1,database_3
```

Use the `--forward` flag to specify a forward lookup:

```cmd
npx linkedql savepoints --forward
```