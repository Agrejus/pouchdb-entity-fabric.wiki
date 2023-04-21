A DbSet can use an index in a single query

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
const found = await context.myFirstDbSet.useIndex("some index").find(w => w.propertyOne === "some value");
```