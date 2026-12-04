# JS Manifest — account.ui.com build check (Session 43)

Retrieved 2026-12-04T07:45Z.

- Route HTML: `https://account.ui.com/login` -> `/assets/index-D2KefnwA.js`
- Current bundle: 7,210,324 B, sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea`
  (last-modified Thu, 03 Dec 2026 09:07:29 GMT)
- Previous (S42): `/assets/index-D-5vDsy0.js`, 7,277,647 B, sha256
  `0c2076d214acea6288930a28cdf17cb6d2126d8604dd9803158b9518891c68ea`

## Delta vs Session 42
- `/api/...` path literal set: 105 vs 105 (identical; includes the known
  `ips.svc` CyberSecure paths that were already present in S30/S42).
- `path:` route literal set: 39 vs 40 — **one route removed: `/billing/:orgId`**.
- Sink counts identical: innerHTML 23, dangerouslySetInnerHTML 18,
  eval/new Function/document.write/insertAdjacentHTML/srcdoc/outerHTML 0.
- Secondary comparison vs S30 `index-CGj0vhTX.js` (sha256 `970b5e85…`): API set
  identical, same single route delta. The build is a rebuild/rollback of known code.

## Client-side regex pass (current bundle)
- Source regexes: 49 `get(...)`/`URLSearchParams` matches, 5 `new URL(...location...)`
  matches. App-level hits are the known router / `?org=` / `?product=` / subscription
  query readers; no new user-controlled source.
- Sink regexes unchanged vs S41: app-level `location.href=` only internal/fixed
  (`/payments/3ds`, React Router, fixed accountPortal root); HTML sinks are React
  `__html`, GTM/jQuery/DOMPurify internals, static CSS, and the server-escaped Zendesk
  `html_body` path. `eval`/`new Function`/`document.write`/`insertAdjacentHTML` 0.
- Restored CyberSecure postMessage bridge (`subscribe.*` / `subscription.*`):
  requires embedded view, `event.source === window.parent`, and
  `dF(origin) = https && hostname-last-two-labels ∈ {ubnt.com, ui.com, uisp.com}`,
  then Zod schema validation; route built with `URLSearchParams`. No HTML sink and no
  attacker-controlled allowed origin (same blocked credentialed-CORS prerequisite).
