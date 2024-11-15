> *[DOCS](Home) • [CLI](CLI)*

-------------------

## Command: `linkedql rollback`

*Interactively perform a rollback operation.*

What it does: loops through each database and initiates a *rollback* to their latest savepoint if any; works interactively by default and lets you preview each query to be run.

> *See related ➞ [`linkedql rollforward`](LinkedQL-Rollforward), [`linkedql commit`](LinkedQL-Commit)*

### Usage

```cmd
npx linkedql rollback
```

Use the `--desc` flag to provide a *rollback description*:

```cmd
npx linkedql rollback --desc="Changes no more relevant"
```

> [!NOTE]
>
> The `--desc` flag will be required if the Linked DB's [`config.require_commit_descs`](Linked-DB#config) is active.
>
> If you ommit the `--desc` flag in this instance, you are prompted for a commit description on a db-by-db basis. This can be useful, depending!

Use the `--select` flag to explicitly list databases to roll back:

```cmd
npx linkedql rollback --select=database_1,database_3
```

Use the `--quiet` flag to turn off SQL previews:

```cmd
npx linkedql rollback --quiet
```