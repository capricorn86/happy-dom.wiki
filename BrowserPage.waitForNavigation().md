Waits for the page to be navigated. This is resolved when the HTML of the new URL has been loaded into the main frame.

This method is useful when JavaScript triggers a redirect or if you click on a link.

**Signature**
```typescript
async waitForNavigation(): Promise<void>;
```

**Returns**
```typescript
Promise<void>
```

**Example**
```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

await page.goto("https://example.com");

// Clicks on a link
page.mainFrame.document.querySelector('a').click();

await page.waitForNavigation();

// Page has been navigated
// Do something with the content here

await browser.close();
```