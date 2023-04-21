Often, there needs to be a way to destroy all of the data in a PouchDB database.  To remove all data from a PouchDB database, use the `empty` method on the DataContext.  Please note, saveChanges does not need to be called, it is called internally.


```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
await context.empty();
```