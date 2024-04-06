IOptionalBrowserPageViewport represents the page viewport.

### Signature

```typescript
interface IOptionalBrowserPageViewport
```

### Example

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

page.setViewport({
   width: 800,
   height: 600,
   devicePixelRatio: 2,
});
```

### Properties

| Property                               | Type                                                                                                                           | Description                                                                                                             |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| width?            | number                                                                                                                        | Page width.                                                                                         |
| height?           | number                                                                                                                        | Page height.                                                                                       |
| devicePixelRatio?                  | number                                                                                                                        | Device pixel ratio.                                                                                              |
