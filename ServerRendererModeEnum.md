### Signature

```typescript
enum ServerRendererModeEnum
```

### Properties

| Name    | Value | Description                                             |
| ------- | ------| ------------------------------------------------------- |
| browser | "browser" | Browser mode will render multiple pages in each Worker and supports file system cache.                                         | 
| page    | "page     | The "page" render mode only renders one page per Worker and therefore doesn't use a VM context for each page, which some environments doesn't support. When the "keepAlive" option is used, it will reuse the Worker and keep any cached data. |        
