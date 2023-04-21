When pushing Proxy classes (entities) to a WebWorker, structuredCloning will fail because Proxy classes cannot be deeply cloned

Work Around - Create a wrapper for comlink and provide the proper cloning mechanism

```typescript
import { transferHandlers, wrap, TransferHandler, expose } from 'comlink';
import { DataContext } from 'pouchdb-entity-fabric';

// handle cloning of proxy object
const proxyTransferhandler: TransferHandler<{ data: any }, any> = {
	canHandle: ((e: any) => {
        // we assume or proxy is e.data
		try {
			const canHandle = e != null && 'data' in e && DataContext.isProxy(e.data ?? {})

			return canHandle;
		} catch {
			return false
		}
	}) as any,
	serialize: (value) => {
		const clone = { ...value, data: { ...value.data } };
		return [clone, []]
	},
	deserialize: (value) => {
		return value;
	}
}

transferHandlers.set("EVENT", proxyTransferhandler);

export { transferHandlers, wrap, expose };
```