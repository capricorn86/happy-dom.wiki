The properties `Window.console` and `BrowserPage.console` are set to an instance of VirtualConsole by default.

VirtualConsole will not output anything to the default console for the environment. It will instead send all messages to the [VirtualConsolePrinter](https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter) stream.

[VirtualConsolePrinter](https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter) can be used to read the log messages from VirtualConsole.

### Signature

```typescript
class VirtualConsole extends Console
```

### Methods

VirtualConsole has the same methods as the Node.js [Console](https://nodejs.org/api/console.html) class.

### Example

```typescript
import { Window, VirtualConsoleLogLevelEnum } from "happy-dom";

const window = new Window();

window.console.log("Test", { test: true });

const log = window.happyDOM.virtualConsolePrinter.readAsString(
   VirtualConsoleLogLevelEnum.log
);

// Will output 'Test {"test": true}' to the NodeJS console
global.console.log(log);
```

### Use Another Console

It is possible to replace the Virtual Console with another console (such as the Node.js console).

```javascript
import { Window } from 'happy-dom';

const window = new Window({ console: global.console });

// Will output 'Test' to the Node.js console
window.console.log('Test');
```