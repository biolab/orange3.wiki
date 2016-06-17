Orange.data.Table -> pandas.DataFrame migration
-----------------------------------------------
_Part of Google Summer of Code 2016, referent: [@sstanovnik](https://github.com/sstanovnik>)._

This page aims to be the progress monitor and later API migration instructions for the pandas migration. See [sstanovnik/orange3:koalas](https://github.com/sstanovnik/orange3/tree/koalas) for the development branch. See [the issue](https://github.com/biolab/orange3/pull/1347) for code comments. 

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
See [this Google Sheet](https://docs.google.com/spreadsheets/d/1yAGeUYut71Imd1c0YGgqp-QgmwtCQZfm9fat_mHvGcQ/edit?usp=sharing) for something with more flexibility than this wiki's tables. 