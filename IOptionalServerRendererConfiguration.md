IOptionalServerRendererConfiguration represents the optional configuration of the server-renderer.

### Signature

```typescript
interface IOptionalServerRendererConfiguration
```

### Example

```typescript
import { ServerRenderer } from "@happy-dom/server-renderer";
import type { IOptionalServerRendererConfiguration } from "@happy-dom/server-renderer";

const renderer = new ServerRenderer(<IOptionalServerRendererConfiguration>{
	outputDirectory: "./output",
});

const results = await renderer.render(["https://example.com/gb/en/"]);

// The rendered HTML
console.log(results[0].url);
console.log(results[0].content);
```

### Properties

| Property                        | Type                                                                                                   | Default                              | Description                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------ | ----------------------------------------------------------------------------- |
| browser?                        | [IOptionalBrowserSettings](https://github.com/capricorn86/happy-dom/wiki/IOptionalBrowserSettings)     |                                      | Browser settings.                                                             |
| logLevel?                       | [ServerRendererLogLevelEnum](https://github.com/capricorn86/happy-dom/wiki/ServerRendererLogLevelEnum) | ServerRendererLogLevelEnum.debug (3) | Log level for the server renderer.                                            |
| debug?                          | boolean                                                                                                | false                                | Enables debugging. This will override "browser.debug.traceWaitUntilComplete". |
| inspect?                        | boolean                                                                                                | false                                | Enables inspector.                                                            |
| help?                           | boolean                                                                                                | false                                | Shows help information and exits.                                             |
| outputDirectory?                | string                                                                                                 | ./happy-dom/render                   | Output directory.                                                             |
| cache.disable?                  | boolean                                                                                                | false                                | Disables all caching.                                                         |
| cache.directory?                | string                                                                                                 | ./happy-dom/cache                    | Directory for caching files.                                                  |
| cache.warmup?                   | boolean                                                                                                | false                                | Warm up by rendering the first item before rendering the rest.                |
| worker.maxConcurrency?          | number                                                                                                 |                                      | Maximum concurrency for the worker. 50% of CPU threads by default.            |
| render.maxConcurrency?          | number                                                                                                 | 10                                   | Maximum concurrency for rendering.                                            |
| render.timeout?                 | number                                                                                                 | 30000                                | Timeout for rendering in milliseconds.                                        |
| render.incognitoContext?        | boolean                                                                                                | false                                | Use incognito context for rendering.                                          |
| render.serializableShadowRoots? | boolean                                                                                                | false                                | Render shadow roots with the "serializable" option set to true.               |
| render.allShadowRoots?          | boolean                                                                                                | false                                | Render all shadow roots, including those that are not serializable.           |
| render.excludeShadowRootTags?   | string[]                                                                                               |                                      | Tags to exclude from shadow root rendering.                                   |
| render.disablePolyfills?        | boolean                                                                                                | false                                | Disable polyfills used for unimplemented functionality.                       |
| urls?                           | Array<string \| [IServerRendererItem](./IServerRendererItem.md)>                                       |                                      | List of URLs to render.                                                       |
| server.start?                   | boolean                                                                                                | false                                | Starts a proxy server.                                                        |
| server.serverURL?               | string                                                                                                 | https://localhost:3000               | Proxy server settings.                                                        |
| server.targetOrigin?            | string                                                                                                 |                                      | Target origin for the proxy server.                                           |
| server.disableCache?            | boolean                                                                                                | false                                | Disables cache for the proxy server.                                          |
| server.disableCacheQueue?       | boolean                                                                                                | false                                | Disables the cache queue for the proxy server.                                |
| server.cacheTime?               | number                                                                                                 | 60000                                | Cache time in milliseconds for the proxy server.                              |
