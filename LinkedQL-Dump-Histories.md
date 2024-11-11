> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [CLI](CLI)*

-------------------

## Command: `linkedql dump-histories`

*Dump database histories to a local histories file.*

What it does: dumps all database histories to a local *histories* file: `histories.json` (or `histories.yml` if found already exists); typically used in combination with [`linkedql replicate`](LinkedQL-Replicate) to perform a migration.

### Usage

```cmd
npx linkedql dump-histories
```