The components of Orange intended for work with SQL data require the following extensions on the postgresql server, where the data is stored:

* quantile - http://pgxn.org/dist/quantile
* binning - Custom extension written by 2ndQuadrant (available [here](https://github.com/biolab/orange3/releases/download/3.1/binning.tar.gz)).  
To install, unpack and run:  
`make install`  
`psql dbname -c "CREATE EXTENSION binning"`
* blocksample - https://github.com/2ndQuadrant/blocksample