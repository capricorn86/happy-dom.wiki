IGoToOptions represents options for the [BrowserFrame.goto()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goto()>), [BrowserFrame.goBack()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goBack()>), [BrowserFrame.goForward()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goForward()>) and [BrowserFrame.goSteps()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goSteps()>) methods.

### Signature

```typescript
interface IGoToOptions extends IReloadOptions
```

### Properties

| Property        | Type                                                                                                                                                                                   | Default | Description      |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ---------------- |
| referrer?       | string                                                                                                                                                                                 |         | Referrer URL.    |
| referrerPolicy? | "" \| "no-referrer" \| "no-referrer-when-downgrade" \| "same-origin" \| "origin" \| "strict-origin" \| "origin-when-cross-origin" \| "strict-origin-when-cross-origin" \| "unsafe-url" |         | Referrer policy. |

### Extends

[IReloadOptions](https://github.com/capricorn86/happy-dom/wiki/IReloadOptions)

### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

await page.goto("https://example.com", {
	referrer: "https://google.com",
	referrerPolicy: "no-referrer",
});
```
