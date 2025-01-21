BrowserContext represents a context where data such as cache and cookies can be shared between its pages.

### Signature:

```typescript
class BrowserContext implements IBrowserContext
```

### Properties

| Property                   | Modifiers | Type                                                                                           | Description               |
| ---------------------- | --------- | ---------------------------------------------------------------------------------------------- | ------------------------- |
| pages                  | readonly  | [BrowserPage](https://github.com/capricorn86/happy-dom/wiki/BrowserPage)[]                     | Pages.                    |
| browser                | readonly  | [Browser](https://github.com/capricorn86/happy-dom/wiki/Browser)                               | Owner Browser.            |
| cookieContainer        | readonly  | [CookieContainer](https://github.com/capricorn86/happy-dom/wiki/CookieContainer)               | Cookie container.         |
| responseCache          | readonly  | [ResponseCache](https://github.com/capricorn86/happy-dom/wiki/ResponseCache)                   | Response cache.           |
| preflightResponseCache | readonly  | [PreflightResponseCache](https://github.com/capricorn86/happy-dom/wiki/PreflightResponseCache) | Preflight response cache. |

### Methods

| Method                                                                                              | Return type     | Description                                                                                                                                       |
| ------------------------------------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [close()](https://github.com/capricorn86/happy-dom/wiki/BrowserContext.close())                         | Promise\<void\> | Closes the context.                                                                                                                               |
| [waitUntilComplete()](https://github.com/capricorn86/happy-dom/wiki/BrowserContext.waitUntilComplete()) | Promise\<void\> | Waits for all ongoing operations to complete. This includes operations done inside loaded pages, such as loading resources and executing scripts. |
| [abort()](https://github.com/capricorn86/happy-dom/wiki/BrowserContext.abort())                         | Promise\<void\> | Aborts all ongoing operations.                                                                                                                    |
| [newPage()](https://github.com/capricorn86/happy-dom/wiki/BrowserContext.newPage())                     | [BrowserPage](https://github.com/capricorn86/happy-dom/wiki/BrowserPage)   | Creates a new page.                                                                                                                               |


### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const context = browser.newIncognitoContext();
const page = context.newPage();

await page.goto("https://example.com");

await browser.close();
```