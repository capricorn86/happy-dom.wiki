CookieContainer represents a container for cookies stored in memory in the [BrowserContext](https://github.com/capricorn86/happy-dom/wiki/BrowserContext).

### Signature

```typescript
class CookieContainer implements ICookieContainer
```

### Methods

| Method                                                                                                                                | Return type | Description      |
| ------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ---------------- |
| [addCookies()](<https://github.com/capricorn86/happy-dom/wiki/CookieContainer.addCookies()>)                | void        | Adds cookies.    |
| [getCookies()](<https://github.com/capricorn86/happy-dom/wiki/CookieContainer.getCookies()>) | [ICookie](https://github.com/capricorn86/happy-dom/wiki/ICookie/)[]        | Returns cookies. |
| [clearCookies()](<https://github.com/capricorn86/happy-dom/wiki/CookieContainer.clearCookies()>) | void        | Clears all cookies. |

### Example

```typescript
import { Browser, CookieSameSiteEnum } from "happy-dom";

const browser = new Browser();

browser.defaultContext.cookieContainer.addCookies([
  {
    key: "key1",
    originURL: "https://example.com",
  },
  {
    key: "key2",
    originURL: "https://example.com",
    value: "value2",
    domain: "example.com",
    path: "/path/to/page/",
    expires,
    httpOnly: true,
    secure: true,
    sameSite: CookieSameSiteEnum.strict,
  }
]);

// Outputs:
// [
//   {
//     key: "key2",
//     originURL: "https://example.com",
//     value: "value2",
//     domain: "example.com",
//     path: "/path/to/page/",
//     expires,
//     httpOnly: true,
//     secure: true,
//     sameSite: "Strict"
//   }
// ];
console.log(
	browser.defaultContext.cookieContainer.getCookies(
		"https://example.com",
		true
	)
);
```
