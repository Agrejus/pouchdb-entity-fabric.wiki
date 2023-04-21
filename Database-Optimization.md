A DataContext can optimize its internal queries by calling `optimize` which adds an index specific to querying DbSets.  Note, the first read may be slow after optimize is called.  Only needs to be called once.


```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    
}

const context = new PouchDbDataContext();

await context.optimize();
```
