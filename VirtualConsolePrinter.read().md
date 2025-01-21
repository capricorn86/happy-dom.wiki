Reads log entries from the console stream. This will clear the stream.

### Signature
```typescript
read(): IVirtualConsoleLogEntry[];
```

### Returns

[IVirtualConsoleLogEntry](https://github.com/capricorn86/happy-dom/wiki/IVirtualConsoleLogEntry)[]


### Example
```typescript
import { Window } from 'happy-dom';

const window = new Window();

window.console.log('Test', { test: true });

const entries = window.happyDOM.virtualConsolePrinter.read();
const log = entries.map(entry => entry.message.join(' ')).join('\n');

// Will output 'Test [object Object]' to the NodeJS console
global.console.log(log);
```