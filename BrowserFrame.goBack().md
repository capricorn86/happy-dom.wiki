Navigates back in history. The promise is resolved after the content has been loaded into the window.

### Signature

```typescript
goto(url: string, options?: IGoToOptions): void;
```

### Parameters

| Parameter | Type                                                                       | Description        |
| --------- | -------------------------------------------------------------------------- | ------------------ |
| options?  | [IGoToOptions](https://github.com/capricorn86/happy-dom/wiki/IGoToOptions) | Options (Optional) |

### Returns

Promise<[Response](https://github.com/capricorn86/happy-dom/wiki/Response) | null>

### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

await page.mainFrame.goBack();

await browser.close();
```
