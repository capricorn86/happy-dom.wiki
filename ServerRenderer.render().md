Renders a list of URL items.

### Signature
```typescript
async render(urls?: Array<string | IServerRendererItem> | null, options?: { keepAlive?: boolean }): Promise<IServerRendererResult[]>;
```

### Parameters
| Parameter | Type | Description |
| ---- | ---- | ----------- |
| urls? | Array\<string\|[IServerRendererItem](https://github.com/capricorn86/happy-dom/wiki/IServerRendererItem)\> | List of URL items |
| options? | { keepAlive?: boolean } | Set "keepAlive" to "true" to keep the Worker's running. This will improve performance when calling this method multiple times (e.g. in a server). |

### Returns

Promise\<[IServerRendererResult](https://github.com/capricorn86/happy-dom/wiki/IServerRendererResult)[]\>