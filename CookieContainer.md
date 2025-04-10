CookieContainer represents as a container for cookies stored in memory in the [BrowserContext](https://github.com/capricorn86/happy-dom/wiki/BrowserContext).

### Signature

```typescript
class CookieContainer implements ICookieContainer
```

### Methods

| Method                                                                                                                 | Return type                                                                                                   | Description   |
| ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------- | ---------------- |
| [addCookies(cookies: IOptionalCookie[])](<https://github.com/capricorn86/happy-dom/wiki/CookieContainer.addCookies()>) | void                                                                                                          | Adds cookies. |
| [getCookies(url: URL                                                                                                   | null = null, httpOnly = false)](<https://github.com/capricorn86/happy-dom/wiki/CookieContainer.getCookies()>) | void          | Returns cookies. |

### Example

```typescript
import { Browser, ICookie } from "happy-dom";

const browser = new Browser();
const context = browser.defaultContext;

browser.defaultContext.cookieContainer.addCookies([
	<ICookie>{
		key: "key1",
		originURL: "https://example.com",
	},
	<ICookie>{
		key: "key2",
		originURL: "https://example.com",
		value: "value2",
		domain: "example.com",
		path: "/path/to/page/",
		expires,
		httpOnly: true,
		secure: true,
		sameSite: CookieSameSiteEnum.strict,
	},
]);

// Outputs: [ { key: "key2", originURL: "https://example.com/path/to/page/", value: "value2", domain: "example.com", path: "/path/to/page/", expires, httpOnly: true, secure: true, sameSite: "Strict", } ]
console.log(browser.defaultContext.cookieContainer.getCookies("https://example.com", true));
```
