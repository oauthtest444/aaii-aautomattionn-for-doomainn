# Session 53 ledger — 2026-12-11T14:47Z (continuation, decision=preserved)

## Build delta
- `account.ui.com` unchanged: `assets/index-Bj_a5ntT.js`
  sha256 `4ae3e72e491df1a812b69501edb2c531fe5b52973f17d3143dc4e58d0313faa4`
  (7,185,182 B), identical to S52.
- `www.ui.com`/`ui.com` unchanged: `data-dpl-id=bb86664e32dc87f955cfb153ecddd407640ef4b0`
  (identical to S52), 37 initial Turbopack chunks.
- `activate.ui.com` unchanged.
- No new route/endpoint/sink/listener to test.

## Fresh authentication
- Account A email-OTP login: `POST /api/sso/v1/login` -> `499` (prefix `WV`);
  maildrop OTP `454814`; `POST /api/sso/v1/login/2fa {"token":"454814"}` -> `200`
  (token is the 6-digit code only, not `WV-454814`); `UBIC_AUTH` set
  `Domain=.ui.com; HttpOnly; Secure; SameSite=lax; Max-Age=2592000`.
- `GET /api/sso/v1/user/self?settings=true&include=tenant` -> `200` (A).

## New in-scope endpoint tests (Not Vulnerable / Unresolved-by-design)
Device-login token flow (config literal `api/sso/v1/user/self/token/{setup,login}`):
- `OPTIONS /api/sso/v1/user/self/token/setup` -> `200` `allow: POST, DELETE, OPTIONS`.
- `GET` both -> `405 METHOD_NOT_ALLOWED`.
- unauth `POST` both -> `401 "is not allowed"`.
- auth `POST {}` -> `400 {"token":["This field is required."]}`.
- strict type validation: `true`/`[""]`/`{"$ne":null}` -> `400 "Not a valid string."`;
  `""` -> `400 "may not be blank"`.
- arbitrary values (`123456` numeric or string, UUID, marker) -> `404` (no lookup,
  no user/device oracle, no session issued). Numbers are coerced to string.
- Result: no auth bypass, no IDOR, no mass assignment. A real server-issued device
  token was not available (would require a device/activation flow), so any
  ownership/replay test is **Unresolved**.
- Evidence: `traffic/session53-token-probes.txt`.

## Runtime client-side re-check (Chrome DevTools MCP)
- `https://account.ui.com/login?redirect=javascript:window.__ocs53=1` -> no execution
  (`window.__ocs53 === null`, 0 `svg[onload]`, raw `javascript:` absent from DOM).
- `https://account.ui.com/login?redirect=https://evil.example/ocs53` -> no navigation
  (stays on account.ui.com).
- Not Vulnerable.

## Recon
- `ui.com/sitemap.xml` -> 82 URLs (unchanged from S39).
- `account.ui.com/robots.txt` = `Disallow: /`; `.well-known/security.txt` 403.
- `www.ui.com/.well-known/security.txt` = static Contact/Policy (no secret).
- `/manifest.json` served the SPA HTML (malformed manifest console error); informational.

## Operator instruction re Discord
- `data/targets.txt` asks for a direct Discord notification if a confirmed vuln is
  found. No finding met the AGENT.md §9 confirmed high-impact bar this session
  (`confirmed-vuln.txt` unchanged, empty), so no notification was sent.

## Status
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged.
