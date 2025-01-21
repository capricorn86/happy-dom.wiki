Adds an event listener.

### Signature
```typescript
readAsString(logLevel?: VirtualConsoleLogLevelEnum): string;
```

### Parameters
| Parameter | Type | Default | Description |
| ---- | ---- | ---- | ----------- |
| logLevel? | [VirtualConsoleLogLevelEnum](https://github.com/capricorn86/happy-dom/wiki/VirtualConsoleLogLevelEnum/) | VirtualConsoleLogLevelEnum.log | This log level or greater (e.g. "log" as level will output "log", "info", "warn" and "error") |

### Returns

string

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