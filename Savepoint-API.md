> *[DOCS](https://github.com/linked-db/linked-ql/wiki) • [API](API)*

-------------------

*Savepoint* is the object representation of a database's savepoint. Each instance implements the following methods:

| API      | Description   |
| :------- | :------------ |
| [`savepoint.name()`](savepoint.name()) | Get the Savepoint's database name. |
| [`savepoint.schema()`](savepoint.schema()) | Get the Savepoint's database schema snapshot. |
| [`savepoint.jsonfy()`](savepoint.jsonfy()) | Return Savepoint instance as plain JSON object. |
| [`savepoint.versionTag()`](savepoint.versionTag()) | Get the Savepoint's version tag. |
| [`savepoint.versionTags()`](savepoint.versionTags()) | Get the list of version tags for the database. |
| [`savepoint.versionState()`](savepoint.versionState()) | Get the Savepoint's version state. |
| [`savepoint.commitDate()`](savepoint.commitDate()) | Get the Savepoint's *commit* date. |
| [`savepoint.commitDesc()`](savepoint.commitDesc()) | Get the Savepoint's *commit* description. |
| [`savepoint.commitRef()`](savepoint.commitRef()) | Get the Savepoint's *commit* reference. |
| [`savepoint.commitPID()`](savepoint.commitPID()) | Get the Savepoint's *commit* PID reference. |
| [`savepoint.rollbackDate()`](savepoint.rollbackDate()) | Get the Savepoint's *rollback* date. |
| [`savepoint.rollbackDesc()`](savepoint.rollbackDesc()) | Get the Savepoint's *rollback* description. |
| [`savepoint.rollbackRef()`](savepoint.rollbackRef()) | Get the Savepoint's *rollback* reference. |
| [`savepoint.rollbackPID()`](savepoint.rollbackPID()) | Get the Savepoint's *rollback* PID reference. |
| [`savepoint.reverseSQL()`](savepoint.reverseSQL()) | Get the *rollback* or *recommit* SQL for preview. |
| [`savepoint.isNextRestorePoint()`](savepoint.isNextRestorePoint()) | Check if Savepoint can be restored. |
| [`savepoint.rollback()`](savepoint.rollback()) | Perform a rollback. |
| [`savepoint.recommit()`](savepoint.recommit()) | Perform a recommit. |

## Instantiation

Instances of `Savepoint` are obtained via the [`database.savepoint()`](database.savepoint()) method and via a [`CREATE`](CREATE), [`ALTER`](ALTER), or [`DROP`](DROP) operation with a `RETURNING` clause set to `SAVEPOINT`.
