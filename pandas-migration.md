Orange.data.Table -> pandas.DataFrame migration
-----------------------------------------------
_Part of Google Summer of Code 2016, referent: [@sstanovnik](https://github.com/sstanovnik>)._

This page aims to be the progress monitor and later API migration instructions for the pandas migration. 

### Goals
 - Compatibility with existing API, deprecation notices where needed. 
 - New Table _is_ `pandas.DataFrame`
 - SQL data source support (not strictly `pandas`)
 - Nice code docs. 

### Progress and TODOs
 - Document and map functionalities. 
    - This includes the new SQL interface. 
 - Correct existing tests and write new tests for basic API functionality. 

### Functionality mapping table

| Aspect / functionality | Orange | pandas | Big Data (e.g. Spark) | Notes |
|---|---|---|---|---|
| Instance (and subclasses) | Instance and RowInstance | Remove.  |  |  |
| weighed instances | A separate vector of weights. | The Series of weights in the actual DataFrame, with a magic name (`__weights__`) |  |  |
| domains |  |  |  |  |
| domain conversion |  |  |  |  |
| X-Y-metas separation | Separate matrix/array for each. | All in one DataFrame, with saved column names for retrieval. |  |  |
| columns | A separate class that maps names to attributes. | Use pandas column selection. |  | pandas does support accessing columns by attribute, but only proper names (see [this issue](https://github.com/pydata/pandas/issues/6508)).  |
| constructors (raw, domain, table, row indices, list) |  |  |  |  |
| saving and reading from a file or URL |  |  |  |  |
| getting, setting and deleting data |  |  |  |  |
| table concatenation | A dedicated function. | Merge, join and concatenate from pandas. |  | We'll have to take care of proper indexing (see the indexing section) and merge strategy. |
| data ownership (views, copies etc.) |  |  |  | a table can currently own its data or just represent a view of another table |
| sparsity |  |  |  |  |
| statistics |  |  |  |  |
| contingency matrices |  |  |  |  |
| filters |  |  |  |  |
| I/O (supported file formats) |  |  |  |  |
| Value/Variable |  |  |  |  |
| Global indexing | Enables instances to each have a unique index (used for sending selections to other widgets) | DataFrames have indices that have globally unique values (sequential). |  |  |
