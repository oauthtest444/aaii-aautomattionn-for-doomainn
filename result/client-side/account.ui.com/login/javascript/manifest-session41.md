# JS Manifest — account.ui.com build check (Session 41)

Retrieved 2026-12-02T02:00Z.

- Route HTML: `https://account.ui.com/login` -> `/assets/index-D-5vDsy0.js`
- New bundle: 7,277,647 B, sha256 `0c2076d214acea6288930a28cdf17cb6d2126d8604dd9803158b9518891c68ea`
  (last-modified Tue, 01 Dec 2026 10:09:45 GMT)
- Previous bundle still served for diff: `/assets/index-D7cQ-F1j.js`
  7,279,731 B, sha256 `f75b4c9c740a61e5794cd7a707e81d17dad65972fe8349a39c3da8fa82fd303a`
- Diff: 104 API path literals both, 43 `path:` route literals both, identical sets
  (0 added / 0 removed). Sink counts identical: innerHTML 23,
  dangerouslySetInnerHTML 18, eval/new Function/document.write/insertAdjacentHTML/
  srcdoc/outerHTML 0. Quoted-literal diff is minifier variable renames plus static
  SVG assets only. => dependency rebuild, no new code/surface.

## Client-side regex pass (new bundle)
- Source regexes: 53 `get(...)`/`URLSearchParams` matches, 5 `new URL(...location...)`
  matches. All app-level hits are the known router/`?org=`/`?product=`/subscription
  query readers; no new user-controlled source.
- Sink regexes: `location.assign/replace` 11 (React Router internals, login redirect
  handler, Stripe 3DS, fixed accountPortal root), `location.href=` 9 (React Router,
  Stripe, TOTP provisioning, fixed `/#profile`), createElement(script/iframe) 0,
  HTML/eval sinks 10 (React `__html`, GTM, jQuery internals), dangerouslySetInnerHTML 2
  (Radix static CSS + html-react-parser Zendesk path). `k0e()` still requires
  http/https and rejects same-origin; `javascript:` remains blocked.
- `message` listeners: 4 (Sentry report dialog, axios same-window, Megaphone bridge
  `event.source===window.parent` + `d0e(origin)` + Zod, MSP IdP setup popup exact
  `origin===window.location.origin`). No new listener.
