# Asynchronous Tasks

## whenAsyncComplete()

Returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that is resolved when all async tasks has been completed.

```javascript
window.happyDOM.whenAsyncComplete().then(() => {
	// Do something when all async tasks are completed.
});
```

## cancelAsync()

This method will cancel all running async tasks.

```javascript
window.setTimeout(() => {
	// This timeout will be canceled
});
window.happyDOM.cancelAsync();
```

# Window Size

## setInnerWidth()

Sets the property `window.innerWidth` and dispatches a "resize" event.

```javascript
window.happyDOM.setInnerWidth(1920);
```

## setInnerHeight()

Sets the property `window.innerHeight` and dispatches a "resize" event.

```javascript
window.happyDOM.setInnerHeight(1080);
```

# URL

## setURL()

Sets the property `window.location.href`.

```javascript
window.happyDOM.setURL('https://localhost:3000');
```
