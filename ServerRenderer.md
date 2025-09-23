ServerRenderer represents an instance of an Happy DOM server renderer.

### Signature

```typescript
class ServerRenderer
```

### Constructor

| Parameter | Type | Description |
| ---- | ---- | ----------- |
| configuration? | [IOptionalServerRendererConfiguration](https://github.com/capricorn86/happy-dom/wiki/IOptionalServerRendererConfiguration) | Configuration. |                                      |

### Methods

| Method                                                                                               | Return type      | Description        |
| -------------------------------------------------------------------------------------------------- | ---------------- | -------------- |
| [render()](https://github.com/capricorn86/happy-dom/wiki/ServerRenderer.render())                             | Promise\<[IServerRendererResult](https://github.com/capricorn86/happy-dom/wiki/IServerRendererResult)[]\>  | Renders a list of URLs.   |
| [close()](https://github.com/capricorn86/happy-dom/wiki/ServerRenderer.close())     | Promise\<void\>  | Closes workers or browser when kept alive using the "keepAlive" option. |

### Example

```typescript
import { ServerRenderer } from "@happy-dom/server-renderer";

const renderer = new ServerRenderer({
	// Your configuration options
});

const results = await renderer.render(["https://example.com/gb/en/"]);

// The rendered HTML
console.log(results[0].url);
console.log(results[0].content);
```