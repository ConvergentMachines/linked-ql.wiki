> *[DOCS](Home) • [CLI](CLI)*

-------------------

## Command: `linkedql config`

*Manage persistent configs.*

What it does: displays the list of your DB-level configs or sets new configs.

> *See related ➞ [`Linked DB Config`](Linked-DB#-linkeddbconfig)*

### Usage

Display the list of configs:

```cmd
npx linkedql config
```

Set new configs:

```cmd
npx linkedql config require_commit_descs=1 database_role=master
```
