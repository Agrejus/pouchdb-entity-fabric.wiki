Sometimes, we need to force a document to be saved for various reasons.  Marking a document as dirty and calling saveChanges will for the document to be saved

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
const found = await context.myFirstDbSet.find(w => w.propertyOne === "some value");

await context.myFirstDbSet.markDirty(found)

await context.saveChanges(); // changes are saved even if there weren't any
```