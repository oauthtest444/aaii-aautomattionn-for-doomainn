# Route Report — www.ui.com/support/warranty/ (legacy microsite)

- Session: 38
- Timestamp: 2026-11-29T20:24Z
- Auth: unauthenticated
- Status: **Not Vulnerable** (client-side)
- Build: legacy Django microsite (not the Next.js app), scripts from
  `content-cdn.svc.ui.com/static/scripts/min/{plugins,main}.min.js` + `/wafflejs`.

## Why this route was tested (new surface)

The current `www.ui.com/sitemap.xml` lists legacy microsite pages that had not
been covered by prior sessions (which focused on the Next.js marketing app and
`account.ui.com`). `/support/warranty/`, `/compliance/`, `/distributors/`,
`/contact/`, `/newsletters/` are served by a legacy Django template that renders
the full request URI into `<meta property="og:url">` and into an inline
`$.fn.globals.set("url", {absolute: ...})` script. That reflected source was
traced to its sinks.

## Sources

| Source | Transport | Sink |
|--------|-----------|------|
| full request URI (`?q=`, `?s=`, `?serial=`, `?email=`, `?utm_source=`, any param) | `GET /support/warranty/?...` | `<meta property="og:url" content="...">` |
| same | same | inline `<script> $.fn.globals.set("url", {absolute: "..."}) </script>` |
| `window.location.href` | inline script | `.includes()` checks only (no DOM/JS sink) |

## Result — Not Vulnerable

- The server percent-encodes the whole query string on reflection:
  `"` -> `%22`, `<` -> `%3C`, `>` -> `%3E`, `'` -> `%27`, `;` -> `%3B`,
  `&` -> `&amp;`. Alphanumeric markers are reflected verbatim, but no
  attribute/JS-string breakout is possible.
- Payloads tested: `"><svg/onload=window.__xss=1>`,
  `</script><svg/onload=window.__xss=1>`, `";window.__xss=1;//`,
  `';window.__xss=1;//`, `<zzmarker>`.
- Runtime (Chrome DevTools, same URL with the `"><svg...` payload):
  `window.__xss === null`, `document.querySelectorAll('svg[onload]').length === 0`,
  `og:url` content is the literal percent-encoded string. No JavaScript executed.
- Host header injection: spoofed `Host` -> CloudFront `403`; `X-Forwarded-Host`
  is not reflected in `og:url`.
- `content-cdn` scripts: `plugins.min.js` has `location.hash`/`location.href`
  only in jQuery/Foundation library internals; `main.min.js` sets the login link
  to `https://account.ui.com/login?redirect=` + the current page href (not
  user-controlled to an external target). No app source -> sink flow.

## Evidence

- `evidence/01-reflection-encoding.txt`
- `evidence/02-runtime-no-execution.txt`
- `evidence/03-host-header.txt`

## Completion status

- Client-side: done (Not Vulnerable).
- Server-side: covered in `result/server-side/www.ui.com/session38-ledger.md`.
- Final: Not Vulnerable.
