DetachedWindowAPI is an API for communicating with the internal [Browser](https://github.com/capricorn86/happy-dom/wiki/Browser) in a detached [Window](https://github.com/capricorn86/happy-dom/wiki/Window). A [Window](https://github.com/capricorn86/happy-dom/wiki/Window) is considered detached when the instance is created directly without going through the Browser API (e.g. `new Window()`).

An instance of DetachedWindowAPI is available as `happyDOM` on the [Window](https://github.com/capricorn86/happy-dom/wiki/Window) object.

### Signature
```typescript
class DetachedWindowAPI
````

### Example 1

```typescript
import { Window } from "happy-dom";

const window = new Window({ url: "https://localhost:3000" });

window.happyDOM.settings.navigation.userAgent =
	"Mozilla/5.0 (X11; Linux x64) AppleWebKit/537.36 (KHTML, like Gecko) HappyDOM/2.0.0";

await window.happyDOM.close();
```

### Example 2

```typescript
import { Window } from "happy-dom";

const window = new Window({ url: "https://localhost:3000" });

window.document.write(`
    <script>
        setTimeout(() => {
            document.body.innerHTML = "Hello World!";
        }, 10);
    </script>
`);

await window.happyDOM.waitUntilComplete();

// Outputs "Hello World!"
console.log(window.document.body.innerHTML);

await window.happyDOM.close();
```

### Constructor

| Parameter    | Type          | Description    |
| ------------ | ------------- | -------------- |
| browserFrame | IBrowserFrame | Browser frame. |

### Properties

| Property              | Modifiers | Type                                                                                         | Description                                             |
| --------------------- | --------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| settings              | readonly  | [IBrowserSettings](https://github.com/capricorn86/happy-dom/wiki/IBrowserSettings)           | Browser settings. The settings can be modified runtime. |
| virtualConsolePrinter | readonly  | [VirtualConsolePrinter](https://github.com/capricorn86/happy-dom/wiki/VirtualConsolePrinter) | API for reading the output of the virtual console when using a [VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole).      |

### Methods

| Method                                                                                                                             | Return type     | Description                                                                                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [close()](<https://github.com/capricorn86/happy-dom/wiki/DetachedWindowAPI.close()>)                                               | Promise\<void\> | Closes the window and associated browser.                                                                                                         |
| [waitUntilComplete()](<https://github.com/capricorn86/happy-dom/wiki/DetachedWindowAPI.waitUntilComplete()>)                       | Promise\<void\> | Waits for all ongoing operations to complete. This includes operations done inside loaded pages, such as loading resources and executing scripts. |
| [abort()](<https://github.com/capricorn86/happy-dom/wiki/DetachedWindowAPI.abort()>)                                               | Promise\<void\> | Aborts all ongoing operations.                                                                                                                    |
| [setURL(url: string)](<https://github.com/capricorn86/happy-dom/wiki/DetachedWindowAPI.setURL()>)                                  | void            | Sets URL without navigating the browser.                                                                                                          |
| [setViewport(viewport: IOptionalBrowserPageViewport)](<https://github.com/capricorn86/happy-dom/wiki/DetachedWindowAPI.setViewport()>) | void            | Sets viewport.                                                                                                                                     |
