Saving changes is the core of persisting data to an underlying PouchDB database.  Changes are only tracked until `saveChanges` is called.  Save changes will add/update/remove any tracked data in the context.  Data from other contexts is not tracked, only data from itself

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
const [addedDocument] = await context.myFirstDbSet.add({
  propertyOne: "some value",
  propertyTwo: "some other value"
});
await context.saveChanges();
```