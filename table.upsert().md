> *[DOCS](Home) • [API](API) • [Table API](Table-API)*

-------------------

Programmatically perform an `UPSERT` query.

An `UPSERT` operation is an `INSERT` operation that automatically converts to an `UPDATE` operation where the given row data matches an existing record in the table by a unique key. The `upsert()` API has the exact same signature as that of the [`insert()`](table.insert()) API. But *UPSERTS* are prohibited from having an `ON CONFLICT`/`ON DUPLICATE KEY` clause of their own.

> *See related ➞ [`UPSERT`](UPSERT)*

## Syntax

*See ➞ `INSERT` ➞ [Syntax](table.insert()#Syntax)*

## Usage

*See ➞ `INSERT` ➞ [Usage](table.insert()#Usage)*

