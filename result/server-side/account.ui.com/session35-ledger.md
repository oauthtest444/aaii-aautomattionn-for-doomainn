# Session 35 ledger — 2026-11-28T19:53Z (continuation, decision=preserved)

## Build deltas
- `account.ui.com`: unchanged `assets/index-D7cQ-F1j.js` (7,279,731 B, sha256
  `f75b4c9c740a61e5794cd7a707e81d17dad65972fe8349a39c3da8fa82fd303a`; identical to S33/S34).
- `www.ui.com`: edge currently serves `dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60`
  (the S33 deploy; S34 observed `d6fbc335…`). Initial chunk hashes still match the S34
  manifest (`02aqcd17vx73t.js` `e0ec54eb…`, `01lu87tmwy33h.js` `cbd9c58b…`,
  `3qz-ufud26idy.js` `4534274d…`) → no new www code.
- `activate.ui.com`: unchanged `assets/index-1CNh1WqS.js`.
- `unifi.ui.com`: behavior changed — all paths (incl. `/static/*.js`) now `302` to
  `account.ui.com/login?redirect=<full original URL>`; bundle no longer fetchable
  unauthenticated (`/static/index-BfxHSOgp.js` → `403`).
- Wildcard `*.ui.com` now `302` to `account.ui.com/login?redirect=<requested host/path>`
  (`https://foo.ui.com/whatever?redirect=https://evil.com` →
  `redirect=https%3A%2F%2Ffoo.ui.com%2Fwhatever%3Fredirect%3Dhttps%3A%2F%2Fevil.com`).
  No open redirect (host stays the requested `*.ui.com`).

## Zendesk create mass-assignment — RESOLVED (negative)
- Correct create body (from bundle call site `Jat`/`l` in `acct.js`):
  `{ticket_form_id:31131542026135, requester:{email,name}, tags:[…],
  subject:"<form-label>: <desc[0:75]>...", comment:{body}, custom_fields:[{id:31131569689239,value:form}]}`.
  The S34 `400 BAD_REQUEST` was due to an incorrect body shape (missing
  `ticket_form_id`/`requester`/`comment`), **not** strict field rejection.
- `GET /zendesk/user` → A's linked user `44644434942359` (`external_id` = A uuid).
  `GET /zendesk/tickets?page=0` → A's own ticket only; `x-ratelimit-limit: 1000`.
- `POST /zendesk/ticket` with a valid shape but `requester` = **B**
  (`overrated.chinchilla337@maildrop.cc`, name `OpenCodeTestB`) → `201`; response
  `requester_id` = **44644434942359 (A)**, not B. Server binds the requester to the
  session user; client `requester`/email is ignored. Ticket `6186219` created as A.
- Cleaned up: `PUT /zendesk/ticket/6186219/close` → `200` (`status:"Closed"`);
  `GET /zendesk/tickets` no longer lists it. Create quota `x-ratelimit-limit: 1`
  (reset `1795900299`, ~72 min) — one shot used, not retried.
- Status: **Not Vulnerable** (no requester/identity mass assignment). Resolves S34
  unresolved item 21.

## SSO trust-device flow — tested, self-scoped (negative)
- `GET /api/sso/v1/user/self/device` → `200` with the current pending device
  `eb4c3895-a77c-4b58-b855-4b7923930b8a` (`device_model`/`user_agent` = login UA,
  `device_name:""`, `simplified_agent`). The id is stable across UA changes → server-side
  session binding, not UA-derived/predictable.
- `POST /api/sso/v1/user/self/device {device_id:"eb4c3895-…", device_name:"S35-test-device"}`
  → `204`; `GET /trusted_devices` → one entry with **server-side hash**
  `954efb4233e932648a05dca0242251fa35455e6179def844ce88983f70512abe` (not SHA-256 of
  the UUID), `device_name:""` (sent name ignored), `is_current_device:true`,
  `last_seen_ip`/`last_seen_location`. After trust, `GET /device` → `404` (pending consumed).
- `POST /user/self/device` with an unknown UUID → `400 DEVICE_ID_INVALID` (server only
  trusts server-issued ids).
- Pre-MFA (`UBIC_2FA` only, no `UBIC_AUTH`): `GET /user/self` `401`;
  `GET /user/self/device`, `GET /trusted_devices`, `POST /user/self/device` all
  `403 PERMISSION_DENIED` → **no password-only trust / MFA bypass**.
- Cleanup: `DELETE /trusted_devices?id=<hash>` → `204`; the current session then
  returns `401 "Session expired"` (deleting the current trusted device revokes the
  bound session — self-only DoS, by design).
- Other probes: `GET /user/self/settings` `200`; `POST /user/self/settings` `405`;
  `POST /user/self/token/setup|token/login` `404`; `POST /user/self/2fa/reset` `404`.
- Status: **Not Vulnerable** (self-scoped; no IDOR, no cross-user trust, no MFA bypass).

## Result
- No new confirmed high-impact finding. `confirmed-vuln.txt` unchanged.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**.
- No Discord notification sent (notification bar not met).
