IReloadOptions represents options for the [BrowserFrame.goto()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goto()>), [BrowserFrame.goBack()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goBack()>), [BrowserFrame.goForward()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goForward()>), [BrowserFrame.goSteps()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goSteps()>) and [BrowserFrame.reload()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.reload()>) methods.

### Signature

```typescript
interface IReloadOptions
```

### Properties

| Property               | Type                                                                                           | Default | Description                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------- | ------- | ----------------------------------------------------------------- |
| hard?                  | boolean                                                                                        | false   | Bypass cache.                                                     |
| timeout?               | number                                                                                         | 30000   | Timeout in ms.                                                    |
| beforeContentCallback? | (window: [BrowserWindow](https://github.com/capricorn86/happy-dom/wiki/BrowserWindow)) => void |         | Hook that is triggered before content is loaded into the document |
| headers?               | string[][] \| { [name: string]: string } \| [Headers](https://github.com/capricorn86/happy-dom/wiki/Headers)                     |         | Request headers.                                                  |

### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

await page.reload("https://example.com", {
   hard: true,
   timeout: 60000,
});
```
