The properties `Window.console` and `BrowserPage.console` are set to an instance of [VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole) by default.

[VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole) will not output anything to the default console for the environment. It will instead send all messages to the VirtualConsolePrinter stream.

VirtualConsolePrinter can be used to read the log messages from [VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole).

### Signature

```typescript
class VirtualConsolePrinter
```

### Properties

| Property | Modifiers | Type    | Description               |
| -------- | --------- | ------- | ------------------------- |
| closed   | readonly  | boolean | Returns true when closed. |

### Methods

| Method                                                                                                               | Return type                                                                                         | Description                                                                                     |
| -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [print()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.print()>)                             | void                                                                                                | Writes a log entry to the stream.                                                               |
| [clear()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.clear()>)                             | void                                                                                                | Clears the stream.                                                                              |
| [addEventListener()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.addEventListener()>)       | void                                                                                                | Adds an event listener.                                                                         |
| [removeEventListener()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.removeEventListener()>) | void                                                                                                | Removes an event listener.                                                                      |
| [dispatchEvent()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.dispatchEvent()>)             | void                                                                                                | Dispatches an event.                                                                            |
| [read()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.read()>)                               | [IVirtualConsoleLogEntry](https://github.com/capricorn86/happy-dom/wiki/IVirtualConsoleLogEntry/)[] | Reads log entries from stream. This will clear the stream.                                      |
| [readAsString()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.readAsString()>)               | string                                                                                              | Reads the stream, where each log entry is stringified. This will clear the stream.              |
| [close()](<https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter.close()>)                      | string                                                                                              | Closes the printer. This will clear the log entries and block any new entries from being added. |

### Events
| Name | Description |
| ---- | ----------- |
| print| Triggered when a new log entry was added |
| clear | Triggered when the `clear()` method was called to clear the console |

### Examples

#### Example 1

```typescript
import { Window } from "happy-dom";

const window = new Window();

window.console.log("Test", { test: true });

const log = window.happyDOM.virtualConsolePrinter.readAsString();

// Will output 'Test {"test": true}' to the NodeJS console
global.console.log(log);
```

#### Example 2

```typescript
import { Browser } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();

page.mainFrame.window.console.log("Test", { test: true });

const log = page.virtualConsolePrinter.readAsString();

// Will output 'Test {"test": true}' to the NodeJS console
global.console.log(log);
```

#### Example 3

```typescript
import { Browser, VirtualConsoleLogLevelEnum } from "happy-dom";

const browser = new Browser();
const page = browser.newPage();
const error = new Error("Test error");

page.mainFrame.window.console.log("Test 1", { test: "test" });
page.mainFrame.window.console.info("Test 2", { test: "test" });
page.mainFrame.window.console.warn("Test 3", { test: "test" });
page.mainFrame.window.console.error("Test 4", { test: "test" }, error);
page.mainFrame.window.console.debug("Test 5", { test: "test" });
page.mainFrame.window.console.assert(false, "Test 6", { test: "test" });
page.mainFrame.window.console.group("Test 7");
page.mainFrame.window.console.log("Test 8", { test: "test" });
page.mainFrame.window.console.groupCollapsed("Test 9");
page.mainFrame.window.console.log("Test 10", { test: "test" });
page.mainFrame.window.console.groupEnd();
page.mainFrame.window.console.group("Test 11");
page.mainFrame.window.console.log("Test 12", { test: "test" });
page.mainFrame.window.console.error("Test 13", error);
page.mainFrame.window.console.groupEnd();
page.mainFrame.window.console.log("Test 14", { test: "test" });
page.mainFrame.window.console.groupEnd();
page.mainFrame.window.console.count("Test 15");
page.mainFrame.window.console.count("Test 15");
page.mainFrame.window.console.countReset("Test 15");

const log = page.virtualConsolePrinter.readAsString(
	VirtualConsoleLogLevelEnum.log
);

/**
Will output:
   Test 1 {"test":"test"}
   Test 2 {"test":"test"}
   Test 3 {"test":"test"}
   Test 4 {"test":"test"} Error: Test error
      at /some/where.js:1:1
   Test 5 {"test":"test"}
   Assertion failed: Test 6 {"test":"test"}
   ▼ Test 7
   Test 8 {"test":"test"}
   ▶ Test 9
   ▼ Test 11
      Test 12 {"test":"test"}
      Test 13 Error: Test error
         at /some/where.js:1:1
   Test 14 {"test":"test"}
   Test 15: 1
   Test 15: 2
   Test 15: 0
**/
global.console.log(log);
```
