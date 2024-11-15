> *[DOCS](Home) • [CLI](CLI)*

-------------------

## Command: `linkedql generate`

*Generate arbitrary schemas into local schema file*

What it does: generates schemas not yet managed by Linked QL into local schema file. 

> *See related ➞ [`linkedql refresh`](LinkedQL-Refresh)*

### Usage

```cmd
npx linkedql generate
```

Use the `--select` flag to explicitly list schemas to generate:

```cmd
npx linkedql generate --select=database_1,database_3
```