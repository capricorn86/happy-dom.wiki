Waits for the page to be navigated. This is resolved when the HTML of the new URL has been loaded into the main frame.

This method is useful when JavaScript triggers a redirect or if you click on a link.

**Signature**
```typescript
setViewport(viewport: IBrowserPageViewport): void;
```

**Returns**
```typescript
void
```

**Example**
```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

page.setViewport({
   width: 1920,
   height: 1080,
   devicePixelRatio: 2
});

// Outputs: 1920
console.log(page.mainFrame.window.innerWidth);

await browser.close();
```