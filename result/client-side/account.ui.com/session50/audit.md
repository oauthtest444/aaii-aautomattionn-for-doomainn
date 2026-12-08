# Session 50 — account.ui.com build delta audit

Timestamp: 2026-12-08T18:04Z (UTC)
Auth: unauthenticated (login entry route); runtime via Chrome DevTools MCP headless.

## Build delta (NEW since Session 49)
- Prior bundle (S43–S49): `https://account.ui.com/assets/index-D2KefnwA.js`
  sha256 `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea` (7,210,324 B).
- **Current bundle: `https://account.ui.com/assets/index-CimrGal6.js`
  sha256 `061429ed5e6199882b7f6ced4151b7690dac5b2d1ae51caa89f77361224f0916`
  (7,216,462 B, +6,138 B).**
- `www.ui.com` / `ui.com`: deploy `dpl=4d3bc89451fb11d0c58f192c16825aaf24bc96d7`
  — unchanged from Session 49 (already audited). No new www code this session.

## Sink / surface recount (exact skill regexes), old vs new
| Metric | Old (D2KefnwA) | New (CimrGal6) |
|---|---|---|
| dangerouslySetInnerHTML (`{{\|:{`) | 2 (raw 18) | 2 (raw 18) |
| `.innerHTML =` | 16 | 16 |
| outerHTML / insertAdjacentHTML / document.write / eval / new Function / srcdoc | 0 | 0 |
| createElement(script/iframe/object/embed) | 0 | 0 |
| postMessage | 4 | 4 |
| message listeners | 4 | 4 |
| location.assign/replace | 13 | 13 |
| location.href = | 13 | 13 |
| window.open | 7 | 7 |
| unique `/api/*` literals | 104 | 104 |
| unique absolute https literals | 42 | 42 |
| unique `path:` route literals | 42 | 42 |

`diff` of the API-literal set and the route-literal set old-vs-new is **empty**.

## String-set diff (linear tokenizer)
- 27,538 old / 27,587 new unique string literals; 1,441 added / 1,392 removed.
- Every added/removed literal is minifier identifier churn (e.g. `uz.paths`→`gB.paths`,
  `hZe`→`IZe`, `wAt`→`qkt`) and a Sentry SDK/plugin version bump (bundle header
  `4.1`→`5.0`); no new endpoint, URL, parameter, sink, or message event.

## Validators re-verified intact in the new bundle
- Redirect validator `FL`: protocol must be `http:`/`https:` AND registrable domain
  is in `aVe=[ubnt.com,ui.com,uisp.com]` (`t.hostname.split('.').slice(-2)`).
- Origin allowlist `LVe = origin.startsWith('https://') && FL(origin)`.
- Megaphone listener `Tqe`: requires `e.source===window.parent`, `LVe(e.origin)`,
  known `eventName` subscription, and Zod `safeParse` before dispatch. Same as prior.
- MSP IdP listener + `window.opener.postMessage(..., window.location.origin)`:
  exact-origin target. Same as prior.
- `dangerouslySetInnerHTML` contexts remain React internals + `html-react-parser`
  (Zendesk `html_body`), identical to audited VULN-20261111-001 (server escapes HTML).

## Runtime confirmation (/login, Chrome MCP)
- `GET /login` 200 (S3), served `assets/index-CimrGal6.js` 200.
- API traffic: `GET https://sso.ui.com/api/sso/v1/user/self?settings=true&include=tenant`
  → 401 (unauthenticated, expected), `GET /api/sso/v1/account-chooser` → 200.
  Both already in the endpoint ledger. No new XHR/fetch endpoint.
- Console errors are only the web-app manifest syntax line and the expected 401; no JS
  exception from the new bundle.

## Conclusion
New `account.ui.com` build is a rebuild (Sentry dependency bump + minifier identifier
churn) with an identical security surface to the previously audited S43–S49 bundle.
No new in-scope route, endpoint, source, sink, flow, or postMessage listener.
Status: **Not Vulnerable** (no new surface).
