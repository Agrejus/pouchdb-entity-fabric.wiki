A DataContext will not persist any changes until `saveChanges` is called.  When a document is removed from a DbSet, it is not yet saved.  Once `saveChanges` is called, the data will be removed from PouchDB.  The document must exist in PouchDB for it to be removed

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
const myDocument: IMyFirstEntity = { 
  // some already added document
}
await context.myFirstDbSet.remove(IMyFirstEntity);
await context.saveChanges();

```