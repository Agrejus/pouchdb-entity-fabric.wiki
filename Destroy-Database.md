A database can be completely destroyed via the DataContext.  Once destroyed, another database will be created if data is persisted to the DataContext.  This is default behavior from PouchDB.

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
await context.destroyDatabase();
```