The properties `Window.console` and `BrowserPage.console` are set to an instance of [VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole) by default.

[VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole) will not output anything to the default console for the environment. It will instead send all messages to the [VirtualConsolePrinter](https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter) stream.

[VirtualConsolePrinter](https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter) can be used to read the log messages from [VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole).

### Signature

```typescript
class VirtualConsolePrinter
```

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

### Methods

| Method                                                                                                 | Return type                  | Description                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------ | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [print()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.print()>)                         | void              |  Writes a log entry to the stream.                                                                                                                                                                     |
| [clear()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.clear()>) | void              | Clears the stream.                                                                    |
| [addEventListener()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.addEventListener()>) | void              | Adds an event listener. |
| [removeEventListener()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.removeEventListener()>)                         | void              | Removes an event listener.                                                                                                                                                             |
| [dispatchEvent()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.dispatchEvent()>)                   | IVirtualConsoleLogEntry[]                          | Dispatches an event.                                                                                                                                      |
| [read()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.read()>)             | void                         | Reads log entries from stream. This will clear the stream.                                                                                                                                                                         |
| [readAsString()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.readAsString()>)                           | string | Reads the stream, where each log entry is stringified. This will clear the stream.                                                                              |                             |
