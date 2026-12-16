# Session 59 — Ledger (2026-12-16T08:27Z, continuation, decision=preserved)

Target: `ui.com` (approved: `ui.com` apex, `www.ui.com`, `account.ui.com`,
`sso.ui.com`, `account.svc.ui.com`, `cloudaccess.svc.ui.com`; `unifi/activate`
observed). Agent: opencode / deepseek-v4.1-flash-free.

## Build delta
- `account.ui.com` bundle `assets/index-q8wgwIKJ.js`
  sha256 `d3d2ee6de6c0ae60d74353319116454896ccffd5017e2dbb3bebca6a56c57786`
  (7,278,462 B) — **identical to S58**. Sink/listener counts identical
  (dangerouslySetInnerHTML 18, innerHTML 23, message listeners 4, eval/Function/
  document.write/srcdoc/insertAdjacentHTML 0). No new surface.
- `www.ui.com` **NEW deploy** `dpl=e1a190d4fe1315f82f44254471e293857bbaca2d`
  (previous S57/S58 `d5cc6df7…`). 40 initial chunks, all HTTP 200 (~3.0 MB).
  Sink counts identical to prior www builds (dangerouslySetInnerHTML 28,
  innerHTML 11, insertAdjacentHTML/document.write/eval/new Function/srcdoc/
  outerHTML 0). Only app-consumed query params remain `appview` and `?link=`;
  `?link=` allowlist intact (`dl.ubnt.com, dl.ui.com, fw-download.ubnt.com`) and
  runtime stripping of `https://evil.example/s59.zip` confirmed. No new
  in-scope endpoint. Evidence:
  `result/client-side/www.ui.com/traffic/session59-www-build.txt`,
  `session59-www-chunk-hashes.txt`.

## Auth
Fresh Account A email-OTP login via curl:
POST `sso.ui.com/api/sso/v1/login` body `{"user":...,"password":...,"remember_me":true}`
-> **499 `required:2fa`** (note: field is `user`, not `username` — API rejects
`username`/`email` with `{"user":["This field is required."]}`). Maildrop OTP
`306215` -> POST `/api/sso/v1/login/2fa` -> **200** `UBIC_AUTH`
(`Domain=.ui.com; HttpOnly; Secure; SameSite=lax`). `/user/self` 200
(uuid `d8946fad-...`).

## Novel endpoint tests (not previously in ledger)
1. **`POST /api/sso/v1/user/{uuid}/roles/beta`** (mined from bundle call site
   `createEarlyAccess(uuid)` -> `POST roles/beta` empty body; client passes
   `profileData.uuid` = self). This endpoint was not in the prior ledger (prior
   `/user/{uuid}/<subresource>` sweep tested only `/roles`, and `/roles/beta`
   GET is 405 -> the route is POST-only).
   - `POST .../user/<A_uuid>/roles/beta` (A session, `{}`) -> **204** (self enroll).
   - `POST .../user/<random_uuid>/roles/beta` -> **403 `mismatching UUID`**.
   - `POST .../user/<B_uuid>/roles/beta` with A session -> **403 `mismatching UUID`**.
   - unauthenticated -> **401** (`... is not allowed`).
   - `GET` -> 405; `OPTIONS` -> `allow: POST, OPTIONS`.
   => Server derives the target from the session and rejects foreign UUIDs.
   **Not Vulnerable** (no IDOR/BAC; no cross-account role grant).
2. **BOLA query/param overrides** on self-scoped sso endpoints (inject B's UUID
   as `uuid`/`user`/`id`/`account`): `GET /user/self/activity`,
   `/user/self/sessions`, `/user/self/addresses` all return byte-identical
   self-scoped responses; `addresses[].user` remains A's UUID.
   **Not Vulnerable.**

Evidence: `result/server-side/account.ui.com/traffic/session59-endpoints.txt`.

## Route ledger
Unchanged: **72 routes (57 done / 14 blocked / 1 removed)**. No new route.
`/user/{uuid}/roles/beta` adds an endpoint variant, not a UI route.

## Outcome
No new confirmed high-impact finding. `result/confirmed-vuln.txt` remains empty.
No Discord notification (none met AGENT.md §9 bar).
