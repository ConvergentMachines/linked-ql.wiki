> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform an `UPSERT` query.

> *See also ➞ [`UPSERT`](UPSERT)*

## Syntax

*See ➞ `INSERT` ➞ [Syntax](INSERT#Syntax)*

## Usage

*See ➞ `INSERT` ➞ [Usage](INSERT#Usage)*

An `UPSERT` operation is an `INSERT` operation that automatically converts to an `UPDATE` operation where provided entry matches an existing record by a unique key. API usage is same as [`insert()`](#tableinsert) but as `upsert()`. But upserts are prohibited from having an explicit "ON CONFLICT"/"ON UPDATE" clause.

