# Session 42 (2026-12-03T06:55Z) — www.ui.com rebuild audit; account unchanged; no new finding

Continuation (latest target-state decision = `preserved`). Runner: GitHub Actions,
Chrome 158 / DevTools MCP at 127.0.0.1:9222.

## Build check
- `account.ui.com` HTML -> `assets/index-D-5vDsy0.js`; downloaded 7,277,647 B,
  sha256 `0c2076d214acea6288930a28cdf17cb6d2126d8604dd9803158b9518891c68ea`
  (identical to Session 41). Sink recount: dangerouslySetInnerHTML 18,
  innerHTML 23, eval/new Function/document.write/insertAdjacentHTML/srcdoc/outerHTML 0.
- `www.ui.com` **new deploy** `dpl=1307abe336eb4c872f2f42237966f37a8de5a287`
  (was `dpl=82699111…` in S41 / `d6fbc335…` in S34). All 36 initial Turbopack
  chunks have new filenames+bodies (0 reused). Manifest:
  `result/client-side/www.ui.com/home/javascript/manifest-session42.md`.
- `sso.ui.com/.well-known/openid-configuration` unchanged (RS256, no oauth endpoints).

## Client-side (www rebuild)
- Initial 36 chunks: no URL/API-driven HTML sink. `dangerouslySetInnerHTML` sites
  are React internals, styled-components `<style>` injection, and static i18n text.
  Only app-consumed query param: `appview`.
- Account-menu module reads `sso.ui.com/api/sso/v1/user/self` (withCredentials) and
  renders `displayName`/`email` via React text and `picture` via `<img src>`; no HTML
  sink (self-scoped data).
- New routes in the rebuilt route allowlist (`/security`, `/security/compliance`,
  `/uid`, `/uisp`, `/integrations/*`, `/physical-security/*`, `/switching/*`, etc.)
  are marketing routes or 301/302 to first-party/out-of-scope hosts
  (`/security` -> `security.ubnt.com`, `/uid` -> `/endpoint`).
- Runtime `?link=` test on the rebuilt `/download/unifi/download-started`:
  `javascript:window.__xss=1` -> query stripped, `window.__xss` stays `null`;
  `https://evil.example/x` -> stripped. Code validator confirmed:
  https-only + hostname in {dl.ubnt.com, dl.ui.com, fw-download.ubnt.com}.
  Lazy chunks: `085_aw0d4hm9j.js`, `1o0hecik4p0yh.js`, `1n7hzpiyv4s3i.js`,
  `1sx_dchlb0l43.js` (only static-translation `dangerouslySetInnerHTML`).

## Server-side (no new in-scope endpoint)
- New www bundle `/api/geo-ip` and `/v1/announcements` resolve to the legacy nginx
  backend and 301 to `/products/` -> `store.ui.com` (out of scope); no same-origin
  proxy. `www /api/sso/v1/user/self` -> 404 (direct sso call, not a proxy).
- No new account/sso/account.svc endpoint; account bundle unchanged from S41.
- CORS/credentialed-CORS, invite role, etc. unchanged (see `unresolved.md`).

## Outcome
- No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.
- No Discord notification (notification bar not met).
- Route ledger unchanged: 64 inventory routes (49 done / 15 blocked).
