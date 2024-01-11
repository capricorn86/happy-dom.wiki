# Browser

Browser represents an instance of a Happy DOM browser.

**Signature:**

```typescript
class Browser implements IBrowser
```

## Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

await page.goto("https://example.com");

await browser.close();
```

## Properties

| Name           | Modifiers | Type               | Description                                             |
| -------------- | --------- | ------------------ | ------------------------------------------------------- |
| contexts       | readonly  | `BrowserContext[]` | Browser contexts. Defaults to one main context.         |
| settings       | readonly  | `IBrowserSettings` | Browser settings. The settings can be modified runtime. |
| console        | readonly  | `Console`          | Console object sent in to the constructor.              |
| defaultContext | readonly  | `BrowserContext`   | Default context.                                        |

## Methods

| Name                                                                                                   | Return type      | Description                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [close()](<https://github.com/capricorn86/happy-dom/wiki/Browser.close()>)                             | `Promise<void>`  | Closes the browser.                                                                                                                               |
| [waitUntilComplete()](<https://github.com/capricorn86/happy-dom/wiki/Browser.waitUntilComplete()>)     | `Promise<void>`  | Waits for all ongoing operations to complete. This includes operations done inside loaded pages, such as loading resources and executing scripts. |
| [abort()](<https://github.com/capricorn86/happy-dom/wiki/Browser.abort()>)                             | `Promise<void>`  | Aborts all ongoing operations.                                                                                                                    |
| [newIncognitoContext()](<https://github.com/capricorn86/happy-dom/wiki/Browser.newIncognitoContext()>) | `BrowserContext` | Creates a new incognito context.                                                                                                                  |
| [newPage()](<https://github.com/capricorn86/happy-dom/wiki/Browser.newPage()>)                         | `BrowserPage`    | Creates a new page.                                                                                                                               |
Browser represents an instance of a Happy DOM browser. The API is similar to the API for [Puppeteer](https://pptr.dev/) and [Playwright](https://playwright.dev/).

**Signature:**
```typescript
class Browser implements IBrowser
```

## Example
```typescript
import { Browser } from 'happy-dom';

const browser = new Browser();
const page = browser.newPage();

await page.goto('https://example.com');

await browser.close();
```

## Properties

| Name | Modifiers | Type | Description |
|------|-----------|------|-------------|
| contexts | readonly  | `[BrowserContext](https://github.com/capricorn86/happy-dom/wiki/BrowserContext)[]` | Browser contexts. Defaults to one main context. |
| settings | readonly  | `[IBrowserSettings](https://github.com/capricorn86/happy-dom/wiki/IBrowserSettings)` | Browser settings. The settings can be modified runtime. |
| console | readonly  | [Console](https://github.com/capricorn86/happy-dom/wiki/Console) | Console object sent in to the constructor. |
| defaultContext | readonly  | [BrowserContext](https://github.com/capricorn86/happy-dom/wiki/BrowserContext) | Default context. |

## Methods

| Name | Return type | Description |
|------|-------------|-------------|
| [close()](https://github.com/capricorn86/happy-dom/wiki/Browser.close) | `Promise<void>` | Closes the browser. |
| [waitUntilComplete()](https://github.com/capricorn86/happy-dom/wiki/Browser.waitUntilComplete) | `Promise<void>` | Waits for all ongoing operations to complete. This includes operations done inside loaded pages, such as loading resources and executing scripts. |
| [abort()](https://github.com/capricorn86/happy-dom/wiki/Browser.abort) | `Promise<void>` | Aborts all ongoing operations. |
| [newIncognitoContext()](https://github.com/capricorn86/happy-dom/wiki/Browser.newIncognitoContext) | `BrowserContext` | Creates a new incognito context. |
| [newPage()](https://github.com/capricorn86/happy-dom/wiki/Browser.newPage) | `BrowserPage` | Creates a new page. |