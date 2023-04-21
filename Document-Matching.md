A DbSet can use document matching to ensure a document belongs in a collection or to check for document equality

### Filter all documents for only the documents that belong in the collection

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
const allDocs = await context.getAllDocs();
const myFirstDbSetDocuments = context.myFirstDbSet.match(...allDocs);
```

### Testing for document equality

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const contextOne = new PouchDbDataContext();
const contextTwo = new PouchDbDataContext();
const foundOne = contextOne.myFirstDbSet.find(w => w.propertyOne === "test");
const foundTwo = contextTwo.myFirstDbSet.find(w => w.propertyOne === "test");
const isMatch = contextOne.myFirstDbSet.isMatch(foundOne, foundTwo);
```