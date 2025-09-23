BrowserFrame represents a browser frame.

### Signature

```typescript
class BrowserFrame implements IBrowserFrame
```

### Properties

| Property    | Modifiers | Type                                                                               | Description                                            |
| ----------- | --------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------ |
| childFrames | readonly  | [BrowserFrame](https://github.com/capricorn86/happy-dom/wiki/BrowserFrame)[]       | Child frames.                                          |
| parentFrame | readonly  | [BrowserFrame](https://github.com/capricorn86/happy-dom/wiki/BrowserFrame) \| null | Parent frame.                                          |
| page        | readonly  | [BrowserPage](https://github.com/capricorn86/happy-dom/wiki/BrowserPage)           | Owner page.                                            |
| window      | readonly  | [BrowserWindow](https://github.com/capricorn86/happy-dom/wiki/BrowserWindow)       | Window instance associated with the frame.             |
| document    | readonly  | [Document](https://github.com/capricorn86/happy-dom/wiki/Document)                 | Document instance associated with the frame.           |
| content     |           | string                                                                             | Set or get the Document content HTML.                  |
| url         |           | string                                                                             | Set or get the Window URL without navigating the page. |

### Methods

| Method                                                                                                  | Return type                  | Description                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [waitUntilComplete()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.waitUntilComplete()>) | Promise\<void\>              | Waits for all ongoing operations to complete. This includes operations such as loading resources and executing scripts.                                                                    |
| [waitForNavigation()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.waitForNavigation()>) | Promise\<void\>              | Waits for the page to be navigated after a link has been clicked or the page is redirected by a script. This is resolved when the HTML of the new URL has been loaded into the main frame. |
| [abort()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.abort()>)                         | Promise\<void\>              | Aborts all ongoing operations.                                                                                                                                                             |
| [evaluate()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.evaluate()>)                   | any                          | Evaluates code or a VM Script in the frame's context.                                                                                                                                      |
| [goto()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goto()>)                           | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Navigates the frame to a URL. The promise is resolved after the content has been loaded into the window.                                                                                   |
| [goBack()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goBack()>)                       | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Navigates back in the frame's history. The promise is resolved after the content has been loaded into the window.                                                                          |
| [goForward()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goForward()>)                 | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Navigates forward in the frame's history. The promise is resolved after the content has been loaded into the window.                                                                       |
| [goSteps()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.goSteps()>)                     | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Navigates in the frame's history by a number of steps. The promise is resolved after the content has been loaded into the window.                                                          |
| [reload()](<https://github.com/capricorn86/happy-dom/wiki/BrowserFrame.reload()>)                       | Promise\<[Response](<https://github.com/capricorn86/happy-dom/wiki/Response>) \| null\> | Reloads the frame.                                                                                                                                                                         |

### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

page.mainFrame.url = "https://example.com";
```
