> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API)*

-------------------

*Table* is the API for table-level operations. Each instance implements the following methods:

| API      | Description   |
| :------- | :------------ |
| [`table.count()`](table.count()) | Count all records in table. |
| [`table.select()`](table.select()) | Programmatically perform a `SELECT` operation. |
| [`table.insert()`](table.insert()) | Programmatically perform an `INSERT` operation. |
| [`table.upsert()`](table.upsert()) | Programmatically perform an `UPSERT` operation. |
| [`table.update()`](table.update()) | Programmatically perform an `UPDATE` operation. |
| [`table.delete()`](table.delete()) | Programmatically perform a `DELETE` operation. |
| [`table.schema()`](table.schema()) | Obtain table schema instance. |

## Instantiation

Instances of `Table` are obtained via the [`database.table()`](database.table()) and [`database.createTable()`](database.createTable()) methods.