> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform an `UPSERT` query.

> *See related ➞ [`UPSERT`](UPSERT)*

## Syntax

*See ➞ `INSERT` ➞ [Syntax](table.insert()#Syntax)*

## Usage

*See ➞ `INSERT` ➞ [Usage](table.insert()#Usage)*

An `UPSERT` operation is an `INSERT` operation that automatically converts to an `UPDATE` operation where provided entry matches an existing record by a unique key. API usage is same as [`insert()`](table.insert()). But *UPSERTS* are prohibited from having an explicit "ON CONFLICT"/"ON UPDATE" clause.

