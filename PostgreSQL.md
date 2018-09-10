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
* Generate random data
```
 with symbols(characters) as (VALUES ('ABCDEFGHIJKLMNOPQRSTUVWXYZ'))
      select ROW_NUMBER() OVER (), string_agg(substr(characters, (random() * length(characters) + 1) :: INTEGER, 1), '') as rnd_string
          from symbols
          join generate_series(1,8) 
              as word(chr_idx) on 1 = 1 -- word length
          join generate_series(1,10000) 
              as words(idx) on 1 = 1 -- # of words
          group by idx
```