BrowserPage represents a browser page (popup window or a tab).

### Signature

```typescript
class BrowserPage implements IBrowserPage
```

### Properties

| Property                   | Modifiers | Type                                                                                           | Description               |
| ---------------------- | --------- | ---------------------------------------------------------------------------------------------- | ------------------------- |
| virtualConsolePrinter                  | readonly  | [VirtualConsolePrinter](https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter)  | API for reading the output of the virtual console. |
| mainFrame               | readonly  | [BrowserFrame](https://github.com/capricorn86/happy-dom/wiki/BrowserFrame)                     | Main frame.               |
| context                | readonly  | [BrowserContext](https://github.com/capricorn86/happy-dom/wiki/BrowserContext)               | Owner context.               |
| console                 | readonly  | Console \| [VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole) | Console object sent in to the constructor or a virtual console.               |
| viewport                 | readonly  | [IBrowserPageViewport](https://github.com/capricorn86/happy-dom/wiki/IBrowserPageViewport) | Viewport.               |
| frames                 | readonly  | [BrowserFrame](https://github.com/capricorn86/happy-dom/wiki/BrowserFrame)[] | All frames associated with the page.               |
| content                 |  | string | Page content HTML.               |
| url                 |  | string | Page URL.               |

### Methods

| Method                                                                                                      | Return type     | Description                                                                                                                                       |
| --------------------------------------------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [close()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.close())                         | Promise\<void\> | Closes the page.                                                                                                                               |
| [waitUntilComplete()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.waitUntilComplete()) | Promise\<void\> | Waits for all ongoing operations to complete. This includes operations such as loading resources and executing scripts. |
| [waitForNavigation()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.waitForNavigation()) | Promise\<void\> | Waits for the page to be navigated after a link has been clicked or the page is redirected by a script. This is resolved when the HTML of the new URL has been loaded into the main frame. |
| [abort()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.abort())                         | Promise\<void\> | Aborts all ongoing operations.                                                                                                                    |
| [evaluate()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.evaluate())                  | any  | Evaluates code or a VM Script in the page's context.                                                                                               |
| [setViewport()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.setViewport())             | void          | Sets the viewport.                                                                                                                  |
| [goto()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.goto())                           | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\>          | Navigates the main frame to a URL. The promise is resolved after the content has been loaded into the window.                                                                                                                 |
| [goBack()](<https://github.com/capricorn86/happy-dom/wiki/BrowserPage.goBack()>)                       | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Navigates back in the main frame's history. The promise is resolved after the content has been loaded into the window.                                                                          |
| [goForward()](<https://github.com/capricorn86/happy-dom/wiki/BrowserPage.goForward()>)                 | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Navigates forward in the main frame's history. The promise is resolved after the content has been loaded into the window.                                                                       |
| [goSteps()](<https://github.com/capricorn86/happy-dom/wiki/BrowserPage.goSteps()>)                     | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Navigates in the main frame's history by a number of steps. The promise is resolved after the content has been loaded into the window.                                                          |
| [reload()](https://github.com/capricorn86/happy-dom/wiki/BrowserPage.reload())                           | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\>          | Reloads the page.                                                                                                                  |



### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

await page.goto("https://example.com");

await browser.close();
```