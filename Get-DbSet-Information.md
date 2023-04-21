Developers can get the information about a DbSet using `info()`

info 
* DocumentType
* IdKeys
* Defaults
* KeyType
* Map
* Readonly
* SplitDbSetOptions

```typescript
export class PouchDbDataContext extends DataContext<DocumentTypes> {
    myFirstDbSet = this.dbset().default<IMyFirstEntity>(DocumentTypes.MyFirstDocument).create();
}

const context = new PouchDbDataContext();
const info = context.myFirstDbSet.info();
```