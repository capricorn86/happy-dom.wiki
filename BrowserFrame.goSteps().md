Navigates steps in history. The promise is resolved after the content has been loaded into the window.

### Signature

```typescript
goSteps(steps?: number, options?: IGoToOptions): Promise<Response | null>;
```

### Parameters

| Parameter | Type                                                                       | Description        |
| --------- | -------------------------------------------------------------------------- | ------------------ |
| steps?    | number                                                                     | Steps              |
| options?  | [IGoToOptions](https://github.com/capricorn86/happy-dom/wiki/IGoToOptions) | Options (Optional) |

### Returns

Promise<[Response](https://github.com/capricorn86/happy-dom/wiki/Response) | null>

### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

await page.mainFrame.goSteps(-1);

await browser.close();
```
