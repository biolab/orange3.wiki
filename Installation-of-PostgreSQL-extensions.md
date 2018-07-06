The components of Orange intended for work with SQL data **require** the following extensions **on the PostgreSQL server (>= 9.5)**, where the data is stored:

* quantile - http://pgxn.org/dist/quantile

    It can be installed with pgxn client:
    ```
    pgxn install quantile
    pgxn load -d mydb quantile
    ```
    
    Or manually (after fetching the source from the link above):
    ```
    make install
    psql dbname -c "CREATE EXTENSION quantile"
    ```

* tsm_system_time
    
    Extension is part of the PostgreSQL contrib.
    ```
    cd contrib/tsm_system_time
    make install
    psql dbname -c 'CREATE EXTENSION tsm_system_time;'
    ```