GlobalWindow represents a window instance detached from a [Browser](https://github.com/capricorn86/happy-dom/wiki/Browser) running in the global scope.

Each Window in Happy DOM is usually a [Node.js VM Context](https://nodejs.org/api/vm.html#vmcreatecontextcontextobject-options) to be able to execute logic inside an isolated environment. GlobalWindow isn't a [Node.js VM Context](https://nodejs.org/api/vm.html#vmcreatecontextcontextobject-options) and will instead run its logic in the global scope.

Running Happy DOM in the global scope can be useful for setting up a test environment running in its own Node process.

The package [@happy-dom/global-registrator](https://github.com/capricorn86/happy-dom/tree/master/packages/@happy-dom/global-registrator) can be used to make this easier to setup.

### Signature

```typescript
class GlobalWindow extends Window
```

### Extends

[Window](https://github.com/capricorn86/happy-dom/wiki/Window)

### Example

```typescript
import { GlobalWindow } from 'happy-dom';

const window = new GlobalWindow();
const document = window.document;

document.write(`
   <script>
       globalThis.helloWorld = 'Hello world!';
   </script>
`);

// Outputs "Hello world!"
console.log(global.helloWorld);

// Close window
await window.happyDOM.close();
```