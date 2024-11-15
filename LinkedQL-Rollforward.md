> *[DOCS](Home) • [CLI](CLI)*

-------------------

## Command: `linkedql rollforward`

*Interactively perform a rollforward operation.*

What it does: loops through each database and initiates a *rollforward* to its latest restore point if any; works interactively by default and lets you preview each query to be run.

> *See related ➞ [`linkedql rollback`](LinkedQL-Rollback), [`linkedql commit`](LinkedQL-Commit)*

### Usage

```cmd
npx linkedql rollforward
```

Use the `--desc` flag to provide a *re-commit description*:

```cmd
npx linkedql rollforward --desc="Changes relevant again"
```

> [!NOTE]
>
> The `--desc` flag will be required if the Linked DB's [`config.require_commit_descs`](Linked-DB#config) is active.
>
> If you ommit the `--desc` flag in this instance, you are prompted for a commit description on a db-by-db basis. This can be useful, depending!

Use the `--select` flag to explicitly list databases to roll forward:

```cmd
npx linkedql rollforward --select=database_1,database_3
```

Use the `--quiet` flag to turn off SQL previews:

```cmd
npx linkedql rollforward --quiet
```