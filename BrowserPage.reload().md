Reloads the current URL.

### Signature
```typescript
reload(options?: IReloadOptions): void;
```

### Parameters
| Parameter | Type | Description |
| ---- | ---- | ----------- |
| options? | [IReloadOptions](https://github.com/capricorn86/happy-dom/wiki/IReloadOptions) | Options |

### Returns

void

### Example
```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

// Reloads the current URL.
await page.reload({
   hard: true,
   timeout: 60000,
});

await browser.close();
```