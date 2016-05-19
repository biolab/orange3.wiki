Orange.data.Table -> pandas.DataFrame migration
-----------------------------------------------
_Part of Google Summer of Code 2016, referent: [@sstanovnik](https://github.com/sstanovnik>)._

This page aims to be the progress monitor and later API migration instructions for the pandas migration. 

### Goals
 - Compatibility with existing API, deprecation notices where needed. 
 - `pandas` interaction should be possible. 
 - SQL data source support (not strictly `pandas`)
 - Nice code docs. 

### Progress and TODOs
 - Document and map functionalities. 
    - This includes the new SQL interface. 
 - Correct existing tests and write new tests for basic API functionality. 

### Functionality mapping table

| `Orange` functionality | Equivalent `pandas` or extension functionality | Notes |
|-----------------------------------|------------------------------------------------|-------|
| Instance (and subclasses) |  | pandas has Series, not rows |
| weighed instances |  |  |
| domains |  |  |
| meta attributes (and x-y-metas separation) |  |  |
| table name |  |  |
| columns |  |  |
| constructors (raw, domain, table, row indices, list) |  |  |
| saving and reading from a file or URL |  |  |
| getting, setting and deleting data |  |  |
| appending and inserting rows |  |  |
| table concatenation |  |  |
| data ownership (views, copies etc.) |  | a table can currently own its data or just represent a view of another table |
| sparsity |  |  |
| statistics |  |  |
| contingency matrices |  |  |
| domain conversion |  |  |
| filters |  |  |
| I/O (supported file formats) |  |  |
| Value/Variable |  |  |
