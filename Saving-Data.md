A DataContext will not persist any changes until `saveChanges` is called.  When a document is added to a DbSet, it is not yet saved.  Once `saveChanges` is called, the data will be persisted to PouchDB

```typescript
import { DataContext } from 'pouchdb-entity-fabric';

export enum DocumentTypes {
    MyFirstDocument = "MyFirstDocument"
}

interface IMyFirstEntity extends IDbRecord<DocumentTypes> {
    propertyOne: string;
    propertyTwo: string;
}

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