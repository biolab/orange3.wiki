Orange.data.Table -> pandas.DataFrame migration
===============================================
_Part of Google Summer of Code 2016, referent: [@sstanovnik](https://github.com/sstanovnik>)._

This page aims to be the progress monitor and later API migration instructions for the pandas migration. See [sstanovnik/orange3:koalas](https://github.com/sstanovnik/orange3/tree/koalas) for the development branch. See [the pull request](https://github.com/biolab/orange3/pull/1347) for code comments. 

### Goals
 - Compatibility with existing API where sensible, deprecation notices where needed. 
 - New Table _is_ `pandas.DataFrame`
 - SQL data source support (not strictly `pandas`)
 - Nice code docs. 

### Progress, TODOs, Functionality mapping table
See [this Google Sheet](https://docs.google.com/spreadsheets/d/1yAGeUYut71Imd1c0YGgqp-QgmwtCQZfm9fat_mHvGcQ/edit?usp=sharing) for something with more flexibility than this wiki's tables. It is basically a development timeline, including both research and TODOs (with detailed notes). Useful for exploring decisions in-depth.

# Migration and developer guide
When this project is "complete", the work will not be over. What follows is a general guide to porting existing code to the new API (because of several breaking changes), what to be mindful of when fixing bugs that could be related to `pandas`, as well as some TODOs that will likely have to be completed to make the product fully stable.

## Porting existing code & general guide
### Indexing
Indexing as it was pre-pandas doesn't exist any more. It is replaced by pure pandas indexing. Read up on it [here](http://pandas.pydata.org/pandas-docs/stable/indexing.html), especially the different behaviours and selectors (like `.ix`) and the notion of integer position and the index. In short, `t.iloc[i]` gets the ith row of the table, whereas `t.loc[i]` returns the row where the index value (in pandas not necessarily an integer) is i. With unique indexing in Orange (explained later), the latter almost never works. 

The default `getitem` (and `setitem`) work on columns. `t[0]` does not return the first row of the table, but the column with the name `0`. See [iterating](#iterating) for an elaboration on this.  

The implementation before pandas had a notion of a unique index (think `_init_ids`). The pandas implementation formalizes that further and sets the pandas index (think `.loc`) to be globally unique. This is done transparently, no modification needed, and works with subsets and such. If tests fail when run in a group, but not by themselves, it's almost always an indexing issue, as that is an omnipresent global state. 

Boolean indexing works with either `loc`, `iloc` or hust `t[...]`. 

### Copies and views (indexing cont'd)
While Tables should be immutable, sometimes one would like to change a value (or a subset of them). Setting the top-left-most element can be done in two ways: `t.iloc[0, 0]` or `t.loc[t.index[0], t.columns[0]]`, or with the explicit index and column if available. This can NOT be done with `t.iloc[0]["col1"]` or `t.iloc[0].loc["col1"]` or `t.iloc[0].iloc[0]` or similar as, in pandas, that most likely creates a copy of the object (but [not always](http://pandas.pydata.org/pandas-docs/stable/indexing.html#returning-a-view-versus-a-copy)).

### Implicit bool
A `pd.DataFrame` has [no implicit boolean value](http://pandas.pydata.org/pandas-docs/stable/gotchas.html#using-if-truth-statements-with-pandas). Do not write `if data` or `if not data`, instead use `if data is not None` or `if data.isnull().any().any()` or similar. Most widgets have this error. 

### Iterating

### Domain and columns

### TableSeries

### Class structure

### Weights

### Categoricals

### Time datatypes and ops

### Sparse

## What to look for when fixing bugs
lalal
when tests fail when run as a group, not by itself, it's an indexing issue (see global indexing)

## Future TODOs
lala
