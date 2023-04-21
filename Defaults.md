A DbSet can have default values when a document is added or retrieved from the database. This is useful to set creationDates and static values that do not change.  This is also useful for retroactively adding properties to an entity.  If a developer is adding a non nullable property, a default can be used to ensure the property is never null.

Below, propertyOne will have a default value of "initial value" on creation and read.  Default values are overwritten by the actual value from the database if there is one.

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
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).defaults({ propertyOne: "initial value" }).create();
}
```