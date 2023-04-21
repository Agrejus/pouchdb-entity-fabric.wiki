Mapping is another powerful tool in the Fluent Builder which allows developers to map resulting data to a different value.  One common use is mapping a string date to a Date object

```typescript
import { DataContext } from 'pouchdb-entity-fabric';

export enum DocumentTypes {
    MyFirstDocument = "MyFirstDocument"
}

interface IMyFirstEntity extends IDbRecord<DocumentTypes> {
    someDate: string;
}

export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).map({ property: "someDate", map: value => new Date(value) }).create();
}
```