# Basics
* tables: `\dt` or `SELECT * FROM pg_catalog.pg_tables`
* Set local schema: `SET search_path = schema1`
* `row_number() over ()` displays row numbers
* `CREATE EXTENSION IF NOT EXISTS "uuid-oosp"` enables uuid creation in queries
* Scripts can be created with the follow structure:
```
DO $$
<<label>>
DECLARE
  {variables}
BEGIN
  {CODE}
END label $$;
```