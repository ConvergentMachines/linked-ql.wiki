> *[DOCS](Home) • [CLI](CLI)*

-------------------

## Command: `linkedql restore`

*Interactively perform a rollback or rollforward operation.*

What it does: works as an alias of the [`linkedql rollback`](LinkedQL-Rollback) and [`linkedql rollforward`](LinkedQL-Rollforward) commands.

*By default, `linkedql rollback` is implied, but you can add the flag `--forward` to imply `linkedql rollforward`.*

> *See related ➞ [`linkedql commit`](LinkedQL-Commit)*

### Usage

Use the `--desc` flag to provide a *restore description*. (REQUIRED)

```cmd
npx linkedql restore --desc="Rollback description"
```

Use the `--forward` flag to specify a rollforward operation:

```cmd
npx linkedql restore --forward --desc="Re-commit description"
```

*(If you ommit the `--desc` flag, you are prompted for a restore description on a db-by-db basis. This can be useful, depending!)*

Use the `--select` flag to explicitly list databases to restore:

```cmd
npx linkedql restore --select=database_1,database_3
```

Use the `--quiet` flag to turn off SQL previews:

```cmd
npx linkedql restore --quiet
```