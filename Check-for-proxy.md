All change tracking works via Proxies.  To check if any object is a proxy object and changes are being tracked, `isProxy` on the DataContext can be used.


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
const myDocument = await context.myFirstDbSet.first();

const isChangeTrackingEnabled = DataContext.isProxy(myDocument);

```