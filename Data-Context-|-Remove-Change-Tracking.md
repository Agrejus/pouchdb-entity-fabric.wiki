If change tracking needs to be removed from a document, it can be spread or stringified/parsed, or use asUntracked on the DataContext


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
const myDocuments = await context.myFirstDbSet.all();

const untracked = DataContext.asUntracked(...myDocuments);

```