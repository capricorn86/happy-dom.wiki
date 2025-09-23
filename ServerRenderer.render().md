Renders a list of URL items.

### Signature
```typescript
async render(urls?: Array<string | IServerRendererItem> | null, options?: { keepAlive?: boolean }): Promise<IServerRendererResult[]>;
```

### Parameters
| Parameter | Type | Description |
| ---- | ---- | ----------- |
| urls? | Array\<string\|[IServerRendererItem](https://github.com/capricorn86/happy-dom/wiki/IServerRendererItem)\> | List of URL items |
| options? | { keepAlive?: boolean } | Options |

### Returns

Promise\<[IServerRendererResult](https://github.com/capricorn86/happy-dom/wiki/IServerRendererResult)[]\>