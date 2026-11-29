# How URL Shorteners Work

A URL shortener stores a long web address and gives it a short code (a slug). When someone opens the short link, the service looks up the slug and redirects the browser to the original address.

## The steps

1. You paste a long URL into a tool such as [urlshort.tr](https://urlshort.tr/).
2. The service creates a short slug and saves the pair in a database.
3. Someone visits the short link.
4. The server answers with a redirect (usually HTTP 301 or 302).
5. The browser opens the original page.

## 301 vs 302

| Code | Meaning | Typical use |
|---|---|---|
| 301 | Moved permanently | Links that will not change |
| 302 | Found (temporary) | Links you may edit later |

## Custom and random slugs

Random slugs are quick. Custom slugs are easier to remember and read aloud. Keep them short and lowercase.

## Next steps

- Keep your links tidy with the [best practices](best-practices.md)
- Track clicks per campaign with [UTM tags](utm-tracking-guide.md)
- Back to the [project home](../README.md) or open [urlshort.tr](https://urlshort.tr/)
