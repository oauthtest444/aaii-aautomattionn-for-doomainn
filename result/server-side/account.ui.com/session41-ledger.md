# Session 41 ledger — 2026-12-02

Continuation (decision=preserved, target_hash 3353d9c6...). Scope unchanged:
`ui.com` apex, `www.ui.com`, `account.ui.com`, `sso.ui.com`, `account.svc.ui.com`,
`cloudaccess.svc.ui.com`, `unifi.ui.com`, `activate.ui.com`. No scope expansion.

## Build check
- `account.ui.com` rotated to `assets/index-D-5vDsy0.js` (7,277,647 B, sha256
  `0c2076d2...68ea`; previous `index-D7cQ-F1j.js` `f75b4c9c...303a`). 104 API path
  literals and 43 route path literals are identical sets; sink counts identical.
  Minified literal diff = variable renames + static SVG assets => dependency
  rebuild only, no new code.
- `www.ui.com` new deploy id `dpl=82699111...` but all 36 initial chunks are
  byte-identical to the Session 34 manifest (0 changed, 0 new).
- `activate.ui.com` `index-1CNh1WqS.js` unchanged; `unifi.ui.com`/wildcard
  `*.ui.com` still 302 to `account.ui.com/login?redirect=...` (no open redirect).

## New tests (all negative)
1. **ACCOUNT_CHOOSER cookie trust** — fresh A login, cookie is opaque
   base64 `~20250930|<blob>|<sig1>|<sig2>|<sig3>`; one-character tamper -> `400
   {"error":"Invalid cookie"}`. Server verifies/signs the cookie; cannot forge
   another account's entry. GET returns only A's saved entry. Not Vulnerable.
2. **Unauthenticated `/user/{uuid}/<subresource>` sweep** — 61 bounded names:
   only `picture` 200 (known excluded low); addresses/2fa/oauth/roles 401; 55
   others 404. No new unauth data endpoint.
3. **account.svc BFF bounded discovery** — 42 plausible paths: only the known
   `zendesk/user`, `zendesk/tickets`, `zendesk/tickets/closed`,
   `zendesk/tickets/ccd`, `chat/queue` resolve; `docs` 403; rest 404.
   Query tamper (`requester_id`, `user`, `email`, `external_id`, page/status)
   returns only A's own data on `tickets/closed` and `zendesk/user` (no BOLA).
4. **CORS re-verification** — sso reflects `https://evil.ui.com` with
   `ACAC:true`; rejects `ui.com.evil.com`; account.svc strict 403. Still needs an
   attacker-controlled `*.ui.com` origin (none exists) -> remains Unresolved.

## Result
- No new confirmed high-impact finding. `result/confirmed-vuln.txt` unchanged.
- Route ledger unchanged: 64 inventory routes (49 done / 15 blocked).
- Evidence: `result/server-side/account.ui.com/traffic/session41-*.txt`,
  `result/client-side/account.ui.com/login/javascript/manifest-session41.md`.

5. **BFF identity-header trust** — `GET /zendesk/user` with B's uuid/email/zendesk
   id in `X-User-Id`, `X-User-UUID`, `X-Account-Id`, `X-Email`,
   `X-Forwarded-User`, `X-Auth-Request-User`, `X-Remote-User`,
   `X-Original-User`, `X-Zendesk-User-Id`, `X-Requester-Id` all still return
   only A's own Zendesk user. Session-bound; no header impersonation.
6. **account.svc CORS allowlist** — `Origin: https://account.ui.com` -> 200 +
   `ACAO`/`ACAC`; `evil.com`, `evil.ui.com`, `null` -> `403 CORS_ERROR`; OPTIONS
   evil -> 403. Strict allowlist, not reflective. Not Vulnerable.
7. **`/api/sso/v1/user/self/2fa/reset`** — exact path (from bundle config, no call
   site): OPTIONS and GET -> 404 (nginx not-found HTML). Dead config; no reset
   primitive. (Prior S19 only tested `/2fa/reset`.)
