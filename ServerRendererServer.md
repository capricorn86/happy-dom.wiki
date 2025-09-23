ServerRendererServer represents an instance of an Happy DOM server renderer proxy server.

### Signature

```typescript
class ServerRendererServer
```

### Constructor

| Parameter | Type | Description |
| ---- | ---- | ----------- |
| configuration? | [IOptionalServerRendererConfiguration](https://github.com/capricorn86/happy-dom/wiki/IOptionalServerRendererConfiguration) | Configuration. |                                      |

### Methods

| Method                                                                                               | Return type      | Description        |
| -------------------------------------------------------------------------------------------------- | ---------------- | -------------- |
| [start()](https://github.com/capricorn86/happy-dom/wiki/ServerRendererServer.start())                             | Promise\<void\>  | Starts the proxy server.   |
| [stop()](https://github.com/capricorn86/happy-dom/wiki/ServerRendererServer.stop())     | Promise\<void\>  | Stops the proxy server. |

### Example

```typescript
import { ServerRendererServer } from "@happy-dom/server-renderer";

const server = new ServerRendererServer({
	server: {
		serverURL: "https://localhost:3000/gb/en/",
		targetOrigin: "https://example.com",
	},
});
await server.start();
```