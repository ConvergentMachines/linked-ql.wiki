> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [CLI](CLI)*

-------------------

## Command: `linkedql rollforward`

*Interactively perform a rollforward operation.*

What it does: loops through each database and initiates a *rollforward* to its latest restore point if any; works interactively by default and lets you preview each query to be run.

### Usage

Use the `--desc` flag to provide a *re-commit description*. (REQUIRED)

```cmd
npx linkedql rollforward --desc="Changes relevant again"
```

*(If you ommit the `--desc` flag, you are prompted for a re-commit description on a db-by-db basis. This can be useful, depending!)*

Use the `--select` flag to explicitly list databases to roll forward:

```cmd
npx linkedql rollforward --select=database_1,database_3
```

Use the `--quiet` flag to turn off SQL previews:

```cmd
npx linkedql rollforward --quiet
```