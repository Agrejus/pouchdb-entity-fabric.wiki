When a document is added/retrieved from a DbSet, it automatically has change tracking enabled.

### Disable Change Tracking
```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
const found = await context.myFirstDbSet.find(w => w.propertyOne === "some value");

context.myFirstDbSet.unlink(found);

found.propertyTwo = "some change";

await context.saveChanges(); // no changes saved
```

### Enable Change Tracking
```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const contextOne = new PouchDbDataContext();
const contextTwo = new PouchDbDataContext();
const found = await contextOne.myFirstDbSet.find(w => w.propertyOne === "some value");

contextOne.unlink(found);
await contextTwo.link(found);
found.propertyTwo = "some change";

await contextOne.saveChanges(); // no changes saved
await contextTwo.saveChanges(); // changes are saved
```