# URL

The URL can be sent as a property to the constructor. The URL defaults to "about:blank".

```javascript
const window = new Window({
   url: 'https://localhost:8080'
});
```

## Changing URL

### setURL()

Sets the property `Window.location.href`.

```javascript
window.happyDOM.setURL('https://localhost:3000');
```

# Window Size

The window size can be sent as properties to the constructor. The window size is 1024px x 768px.

```javascript
const window = new Window({
   innerWidth: 1920,
   innerHeight: 1080
});
```

## Changing Window Size

### setInnerWidth()

Sets the property `Window.innerWidth` and dispatches a "resize" event.

```javascript
window.happyDOM.setInnerWidth(1920);
```

### setInnerHeight()

Sets the property `Window.innerHeight` and dispatches a "resize" event.

```javascript
window.happyDOM.setInnerHeight(1080);
```

# Settings

Settings can be sent to the constructor.

```javascript
const window = new Window({
   settings: {
       disableJavaScriptFileLoading: true,
       disableJavaScriptEvaluation: true,
       disableCSSFileLoading: true,
       disableIframePageLoading: true,
       disableComputedStyleRendering: true,
       enableFileSystemHttpRequests: true,
       device: {
          mediaType: 'print',
          prefersColorScheme: 'dark
       }
    }
});
```

## Available Settings

| Name | Description | Default Value |
|------|-------------|---------------|
| disableJavaScriptFileLoading | Set it to "true" to disable JavaScript file loading. | false |
| disableJavaScriptEvaluation | Set it to "true" to completely disable JavaScript evaluation. | false |
| disableCSSFileLoading | Set it to "true" to disable CSS file loading in HTMLLinkElement. | false |
| disableIframePageLoading | Set it to "true" to disable page loading in HTMLIFrameElement. | false |
| disableComputedStyleRendering | Set it to "true" to disable the simulation of rendering when calculating computed style. The rendering process will convert values such as "rem", "em", "cm" etc. to pixels. However, it is currently very limited and will therefore not give the same result as the browser. | false |
| enableFileSystemHttpRequests | Set it to "true" to enable file system HTTP requests using XMLHttpRequest. | false |
| device.mediaType | Used by media queries. Acceptable values are "screen" or "print". | "screen" |
| device.prefersColorScheme | Used by media queries. Acceptable values are "light" or "dark". | "light" |

## Changing Settings

Settings are available in the `Window.happyDOM.settings`object and can be changed runtime.

```javascript
const window = new Window();

window.happyDOM.settings.disableJavaScriptFileLoading = true;
window.happyDOM.settings.disableJavaScriptEvaluation = true;
window.happyDOM.settings.disableCSSFileLoading = true;
window.happyDOM.settings.disableIframePageLoading = true;
window.happyDOM.settings.disableComputedStyleRendering = true;
window.happyDOM.settings.enableFileSystemHttpRequests = true;
window.happyDOM.settings.device.mediaType = 'print';
window.happyDOM.settings.device.prefersColorScheme = 'dark';
```