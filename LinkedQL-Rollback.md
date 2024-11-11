> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [CLI](CLI)*

-------------------

## Command: `linkedql rollback`

*Interactively perform a rollback operation.*

What it does: loops through each database and initiates a *rollback* to their latest savepoint if any; works interactively by default and lets you preview each query to be run.

### Usage

Use the `--desc` flag to provide a *rollback description*. (REQUIRED):

```cmd
npx linkedql rollback --desc="Changes no more relevant"
```

*(If you ommit the `--desc` flag, you are prompted for a rollback description on a db-by-db basis. This can be useful, depending!)*

Use the `--select` flag to explicitly list databases to roll back:

```cmd
npx linkedql rollback --select=database_1,database_3
```

Use the `--quiet` flag to turn off SQL previews:

```cmd
npx linkedql rollback --quiet
```