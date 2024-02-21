Sets the page viewport.

### Signature
```typescript
setViewport(viewport: IBrowserPageViewport): void;
```

### Parameters
| Parameter | Type | Description |
| ---- | ---- | ----------- |
| viewport | [IBrowserPageViewport](https://github.com/capricorn86/happy-dom/wiki/IBrowserPageViewport) | Viewport object |

### Returns

void

**Example**
```typescript
import { Window } from "happy-dom";

const window = new Window();

window.happyDOM.setViewport({
   width: 1920,
   height: 1080,
   devicePixelRatio: 2
});

// Outputs: 1920
console.log(window.innerWidth);

await window.happyDOM.close();
```