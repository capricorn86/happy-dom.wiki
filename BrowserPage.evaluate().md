Evaluates code or a VM Script in the context of the page.

### Signature
```typescript
evaluate(script: string | Script): any;
```

### Returns

any

### Example
```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

page.evaluate('document.body.innerHTML = "<span>hello world</span>";');

// Outputs: "hello world"
console.log(page.mainFrame.document.querySelector('span').innerText);

page.evaluate(new Script('document.body.innerHTML = "<span>Hello world!!!!</span>";'));

// Outputs: "Hello world!!!!"
console.log(page.mainFrame.document.querySelector('span').innerText);

await browser.close();
```