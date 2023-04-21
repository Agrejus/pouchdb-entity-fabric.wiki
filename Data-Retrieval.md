A Data context has many different methods available for reading data from a collection

* `all()` - Read all the data in the dbset
* `filter(selector)` - Filter and return data in the dbset that matches the filter selector
* `find(selector)` - Find and return one entity in the dbset that matches the filter selector
* `get(ids)` - Get one or more entities by their id
* `first()` - Get the first entity in the dbset
* `query()` - Query the document collection