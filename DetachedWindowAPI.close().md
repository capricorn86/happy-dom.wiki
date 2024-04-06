Closes the window and associated browser.

The difference between `Window.close()` and `DetachedWindowAPI.close()` is that this method will return a promise that is resolved when all operations has been aborted.

### Signature
```typescript
async close(): Promise<void>;
```

### Returns

Promise\<void\>