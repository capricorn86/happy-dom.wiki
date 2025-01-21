IVirtualConsoleLogEntry represents a [VirtualConsole](https://github.com/capricorn86/happy-dom/wiki/VirtualConsole) log entry.

### Signature

```typescript
interface IVirtualConsoleLogEntry
```

### Properties

| Property            | Type                                                                                              | Default | Description |
| ------------------- | ------------------------------------------------------------------------------------------------- | ------- | ----------- | 
| type | [VirtualConsoleLogTypeEnum](https://github.com/capricorn86/happy-dom/wiki/VirtualConsoleLogTypeEnum)  |             | Entry type.                              |
| level  | [VirtualConsoleLogLevelEnum](https://github.com/capricorn86/happy-dom/wiki/VirtualConsoleLogLevelEnum)    |             | Log level.  |
| message  | Array<string \| object>    |             | Message.  |
| group  | [IVirtualConsoleLogGroup](https://github.com/capricorn86/happy-dom/wiki/VirtualConsoleLogLevelEnum) \| null    |             | Group.  |
