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

# Migration guide
When this project is "complete", the work will not be over. What follows is a general guide to porting existing code to the new API (because of several breaking changes), what to be mindful of when fixing bugs that could be related to `pandas`, as well as some TODOs that will likely have to be completed to make the product fully stable.

## Porting existing code
lalala

## What to look for when fixing bugs
lalal

## Future TODOs
lala
