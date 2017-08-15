# Lessons Learned
* Table names are case sensitive, Column names are not
* Same table cannot be used in `delete from` and `select` sub-query
  * Cannot do this: `DELETE FROM table_a WHERE id IN ( SELECT id FROM table_a )`
  * Instead you can: `DELETE FORM table_a WHERE id IN ( SELECT id FROM ( SELECT id FROM table_a ) AS ids )`
* innoDB detects deadlocks but cannot prevent them.
  * Avoid by performing queries that don't use same tables
  * Adding `FOR UPDATE` at end of `SELECT` queries
  * Performing small short queries
  * `SHOW ENGINE innodb STATUS` will return last deadlock information
* No `with` clauses. For complex queries, try using views or temporary tables to break it into manageable chunks
* Variables cannot hold more than a single value. Use temporary tables for such actions
* Temporary tables can be created out of select statements ([create temporary table select](https://stackoverflow.com/a/5859469/6071842))