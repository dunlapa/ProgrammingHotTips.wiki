# ember (2.13.4)
* `model.set(...)` triggers computed property updates
  * Conversely, setting a model attribute without `set()` will allow a model value to be changed while not triggering updates
* `model.property` of a computed property will return the function for computing the property
  * `model.get('property')` will cause the property to compute and return computed value
  * To be safe, always use `model.get(...)`

# ember-data (2.13.2)
* Records are not removed from `store` until explicitly remove (`model.deleteRecord()` / `model.unloadRecord()`)
  * To remove client side records without effecting DB:
    1. Break relationships of models ([Removing Relationships](https://guides.emberjs.com/v2.14.0/models/relationships/#toc_removing-relationships))
    1. `model.unloadRecord()` on each model
    1. If the API call does not return an association with id, you will have to explicitly rebuild the relationship
    1. Repeat this for each model in dependency chain
* ~~deleted records don't appear in `store.peekAll()`~~
  * This seems to only be the case in tests
* deleted records must be unloaded **if**:
  * The api will return a record with the same id of the deleted record
* `record.rollbackAttributes()` of a new (state is `uncommitted`) record will remove record from store
* `store.unloadAll()` is currently broken. Don't use!
* `store.filter()` returns a live array. In other words, it magically updates itself as records are added and removed through API calls.
  * `store.filter()` is also deprecated. Avoid!

# testing
* Always `assert.expect()`. This keeps the test from ending before all async procedures have finished.
* Mirage `server.db` modifications can carry over into other tests.