Navigates the frame to a URL. The promise is resolved after the content has been loaded into the window.

### Signature
```typescript
goto(url: string, options?: IGoToOptions): void;
```

### Parameters
| Parameter | Type | Description |
| ---- | ---- | ----------- |
| url | string | URL |
| options? | [IGoToOptions](https://github.com/capricorn86/happy-dom/wiki/IGoToOptions) | Options (Optional) |

### Returns

Promise<[Response](https://github.com/capricorn86/happy-dom/wiki/Response) | null>

### Example
```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

// Navigates to URL
await page.mainFrame.goto('https://example.com', {
   referrer: 'https://github.com/capricorn86/happy-dom/',
   referrerPolicy: 'origin-when-cross-origin'
});

await browser.close();
```