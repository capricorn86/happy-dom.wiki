IOptionalCookie represents a cookie with optional properties sent in as a parameter to [CookieContainer.addCookies()](https://github.com/capricorn86/happy-dom/wiki/CookieContainer.addCookies()).

### Signature

```typescript
interface IOptionalCookie
```

### Properties

| Property  | Type               | Default | Description |
| --------- | ------------------ | ------- | ----------- |
| key?       | string             |         | Key.        |
| originURL? | URL                |         | Origin URL. |
| value?     | string \| null     |         | Value.      |
| domain?    | string             |         | Domain.     |
| path?      | string             |         | Path.       |
| expires?   | Date \| null       |         | Expires.    |
| httpOnly?  | boolean            |         | HTTP only.  |
| secure?    | boolean            |         | Secure.     |
| sameSite?  | CookieSameSiteEnum |         | Same site.  |
