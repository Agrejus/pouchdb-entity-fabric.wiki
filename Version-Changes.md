### 2.0.0 -> 2.0.2
- Renamed `withoutReference()` to `lazy()` on a SplitDbSet
- Renamed `withOnlyFromReference()` to `include()` on a SplitDbSet

### 2.0.0 -> 2.0.1
- Added `withOnlyFromReference()` to a DbSet to allow for lazy loading of certain properties from the SplitDbSet

### 1.4.5 -> 2.0.0
- Internal rewrite of core code
- Changed how a `DbSet` is initialized.  
- Added Experimental Data Context with document splitting allowing for full deletions
    - Introduces split and unmanaged split db sets
- Removed deprecated properties and functions
- Changed `pouchdb`, `pouchdb-adapter-memory`, and `pouchdb-find` to peer dependencies
- Added a `query` function on DbSets
- Removed event registration, should use DbSet extenders instead
- Fixed bug in mapping
- Exported new `types` property from a `DbSet` so dev's can get the exact result and modification types


### 1.4.4 -> 1.4.5 
- Fixed bug with `.upsert()` when spreading two objects with optional property
- Added `markDirty()` to `DbSet`.  Allows users to force an object to be marked as dirty so it can be saved

### 1.4.3 -> 1.4.4 
- Added `.useIndex()` to `DbSetBuilder` and to `DbSet`
    - Can set a default index or use an index one time
- Changed `.extend()` in the `DbSetBuilder` to allow extend to be called more than once

### 1.4.2 -> 1.4.3 
- Added `.upsert()` to `DbSet`
    - Will either add or update an existing document
    - Can upsert adds and updates at the same time
    - Slower than `.add()`.  If you know the documents are going to be added, use `.add()` for much better performance, especially with large amounts of data
- Fixed bug in the `DbSetBuilder` where the retrieve defaults were not being applied property when add and retrieve where different
- Fixed issue with `.link()` showing entity as changed after attaching

### 1.4.1 -> 1.4.2 
- Added `.previewChanges()` to `DataContext`
- Changed processing order of changes
    - **Old**: Adds, Removals, Updates
    - **New**: Removals, Adds, Updates
    - Will now remove entities first, this will help with single instance dbset's when users want to remove and add.  `saveChanges()` will only need to be called once now in this case instead of between the removal and add
- Changed `DbSet` key building in the fluent API.  Options are now:
    - `add()` to start a chaining operation to build the Id
    - `none()` tell the dbset that the key should be the document type.  This will only allow a max of one entity in the dbset
    - `auto()` automatically generate a key for the dbset.  This is currently the default when `keys()` is not supplied to the fluent API.
- Exported `DeepPartial`
- Changed `first()` on `DbSet` to return `Entity | undefined` instead of `Entity`
- Fixed bug with `DbSet` fluent API when trying to use `.on()`, events were not being called
- Added `.map()` to `DbSet` fluent API
- Changed `.link()` to return the linked entities, please use the returned entities now

### 1.4.0 -> 1.4.1 
- Fixed `.add()` on `DbSet` where intellisense types were not showing after using `.exclude()`
- Added `.instance()` to `DbSet`

### 1.3.0 -> 1.4.0 
- Removed `createDbSet` as it was deprecated, please use `dbset` fluent api
- Added ability to mark a dbset as readonly, this means entities can only be added or removed, updates are not possible
- The `extend` parameter on the `create()` method for the dbset fluent api has been deprecated, please use `.extend()` instead
- Created a fluent api for indexes (`$indexes`) property on the data context for manipulating indexes
- Minor internal changes to `DataContext`
- Minor bug fixes

### 1.2.0 -> 1.3.0 
- Renamed `attach()` to `link()` on `DbSet<>`
- Renamed `detach()` to `unlink()` on `DbSet<>`
- Deprecated `attach()` on `DbSet<>`
- Deprecated `detach()` on `DbSet<>`
- Deprecated `createDbSet()` on `DataContext<>`
- Added `DbSetBuilder<>`.  Called inside of `DataContext<>` using `this.dbset()`
- Added `purge()` on `DataContext<>`
- Added `protected createDb()` on `DataContext<>`
- `getAllDocs()` will now return tracked entities
- Added `asUntracked()` to `DataContext<>`
- Added `isProxy()` to `DataContext<>`
- Improved persistance performance for removing entities by id:

|                          |      v1.2.0      | v1.3.0   |
| ------------------------ | ---------------- | -------- |
| `saveChanges` removing by id - 1 Entity | ~20ms            | ~10ms    |
| `saveChanges` removing by id - 50 Entities | ~50ms        | ~30ms   |
| `saveChanges` removing by id - 2000 Entities | ~8200ms         | ~2000ms | 

### 1.1.0 -> 1.2.0 
- Added `empty()` to `DataContext<>`
- Added `destroyDatabase()` to `DataContext<>`
- Added `optimize()` to `DataContext<>`
- Added `get()` to `DbSet<>`
- Improved persistance performance:

|                          |     PouchDB (v1.1.0)      |      v1.1.0      |     PouchDB (v1.2.0)      | v1.2.0  |
| ------------------------ | ------------------------- | ---------------- | ------------------------- | ------- |
| `saveChanges` - 1 Entity |             N/A           | ~10ms            | ~10ms (bulk docs)         | ~10ms   |
| `saveChanges` - 50 Entities |          N/A           | ~850ms           | ~110ms (bulk docs)        | ~115ms  |
| `saveChanges` - 2000 Entities |          N/A         | ~30000ms         | ~8700ms (bulk docs)       | ~8800ms |

### 1.0.0 -> 1.1.0 
- DbSet `add()` and `addRange()` method now return a refererence to added entity.  Can now be treated like a factory that creates the object
- Entities need to inherit from `IDbRecord<TDocumentType>` or have the following properties:
    - `readonly _id: string;`
    - `readonly _rev: string;`
    - `DocumentType: TDocumentType;`
- Removed `AttachedEntity<>`, using above mechanism instead.  This will eliminate the need to recast types after they are added to the context
- Removed `onBeforeAdd()` method on `DbSet<>`
- Removed `removeRange()` method on `DbSet<>`.  Replaced by `remove()`
- Removed `addRange()` method on `DbSet<>`.  Replaced by `add()`
- Removed `removeAll()` method on `DbSet<>`.  Replaced by `empty()`
- Removed `removeRangeById()` method on `DbSet<>`.  Replaced by `remove()`
- Removed `removeById()` method on `DbSet<>`.  Replaced by `remove()`
- Added `on()` method to allow for adding events to the `DbSet<>`.  Event types: `"add"`, `"remove"`
- Added `on()` method to allow for adding events to the `DataContext<>`. Event Types: `"entity-created"`, `"entity-removed"`, `"entity-updated"`
- Added ability to exclude properties when using `add()` methods on `DbSet<>`.  This allows users to exlucde properties and set them later, which is useful for creating default property values.  Example below list of changes
- Changes name of `removeAll()` to `empty()` on `DbSet<>`
- Overloaded `remove()` on `DbSet<>` to replace extra functions (above)
- Added `first(): Promise<TEntity>` method to get the first item in the `DbSet<>`
- Added `first(): Promise<TEntity>` method to get the first item in the `DbSet<>`
- Added `hasPendingChanges()` method to `DataContext<>` for devs to check and see if the context has any pending changes that need to be saved

### 1.0.0
- Initial Release