Waits for the frame to be navigated. This is resolved when the HTML of the new URL has been loaded into the frame.

This method is useful when JavaScript triggers a redirect or if you click on a link.

### Signature
```typescript
async waitForNavigation(): Promise<void>;
```

### Returns

Promise\<void\>

### Example
```typescript

// Clicks on a link
page.mainFrame.document.querySelector('a').click();

// Waits for the navigation to complete
await page.mainFrame.waitForNavigation();
```