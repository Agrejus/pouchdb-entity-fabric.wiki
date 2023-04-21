A DbSet can exclude properties from a DbSet when they are added.  Exclusions are often paired with defaults to set values on creation of an entity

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
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument)
        .defaults({ propertyOne: "initial value" })
        .exclude("propertyOne")
        .create();
}

const context = new PouchDbDataContext();
const [added] = await context.myFirstDbSet.add({ propertyTwo: "value" });

// propertyOne is set after add is called and will be "initial value"

await context.saveChanges();


```