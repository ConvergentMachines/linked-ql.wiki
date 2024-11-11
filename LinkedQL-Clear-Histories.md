> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [CLI](CLI)*

-------------------

## Command: `linkedql clear-histories`

*Permanently erase savepoint histories.*

What it does: irreversibly deletes savepoint records for all databases.

### Usage

Use the `--select` flag to explicitly list histories to clear. (REQUIRED)

```cmd
npx linkedql clear-histories --select=database_1,database_3
```

```cmd
npx linkedql clear-histories --select=*
```