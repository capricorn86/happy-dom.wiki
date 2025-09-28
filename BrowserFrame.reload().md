Reloads the current URL.

### Signature
```typescript
reload(options?: IReloadOptions): void;
```

### Parameters
| Parameter | Type | Description |
| ---- | ---- | ----------- |
| options? | [IReloadOptions](https://github.com/capricorn86/happy-dom/wiki/IReloadOptions) | Options (Optional) |

### Returns

void

### Example
```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

// Reloads the current URL.
await page.mainFrame.reload({
   referrer: 'https://github.com/capricorn86/happy-dom/',
   referrerPolicy: 'origin-when-cross-origin'
});

await browser.close();
```