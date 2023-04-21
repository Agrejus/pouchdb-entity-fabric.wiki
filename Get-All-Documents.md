A DataContext can get all documents within a PouchDB database, instead of getting documents from each DbSet

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
  
}

const context = new PouchDbDataContext();

const allDocs = await context.getAllDocs();
```