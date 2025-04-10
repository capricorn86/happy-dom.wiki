ICookie represents a cookie.

### Signature

```typescript
interface ICookie
```

### Properties

| Property  | Type               | Default | Description |
| --------- | ------------------ | ------- | ----------- |
| key       | string             |         | Key.        |
| originURL | URL                |         | Origin URL. |
| value     | string \| null     |         | Value.      |
| domain    | string             |         | Domain.     |
| path      | string             |         | Path.       |
| expires   | Date \| null       |         | Expires.    |
| httpOnly  | boolean            |         | HTTP only.  |
| secure    | boolean            |         | Secure.     |
| sameSite  | [CookieSameSiteEnum](https://github.com/capricorn86/happy-dom/wiki/CookieSameSiteEnum/) |         | Same site.  |
