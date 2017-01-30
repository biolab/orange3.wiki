The components of Orange intended for work with SQL data require the following extensions on the postgresql server (>= 9.5), where the data is stored:

* quantile - http://pgxn.org/dist/quantile
* tsm_system_time
    
    Extension is part of the PostgreSQL contrib.
    ```
    cd contrib/tsm_system_time
    make install
    psql dbname -c 'CREATE EXTENSION tsm_system_time;'
    ```