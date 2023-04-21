PouchDB Entity Fabric uses the concept of a DataContext and DbSet's.  A DataContext points to one PouchDB database and a DbSet points to different document collections within that database.  A DataContext has a generic argument that corresponds to the allowed document types that can be used for the DbSets.  To get started, [create](s) your first data context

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
    myFirstDbSet = this.dbset<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}
```
