# ember (2.13.4)

## ember-data (2.13.2)
* deleted records don't appear in `store.peekAll()`
* deleted records must be unloaded **if**:
  * The api will return a record with the same id of the deleted record
