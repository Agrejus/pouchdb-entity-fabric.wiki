Create a new data context class by inheriting from `DataContext<>` and create a document type enum.

```typescript
import { DataContext } from 'pouchdb-entity-fabric';

export enum DocumentTypes {
    MyFirstDocument = "MyFirstDocument"
}

export class PouchDbDataContext extends DataContext<DocumentTypes> {
// DbSets will be declared here
}
```