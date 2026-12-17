# Session 61 — build delta + content-type mass-assignment variants (2026-12-17T12:48Z UTC)

## Build delta
- account.ui.com HTML 200 (1513 B); bundle `assets/index-DyXNXtzg.js` sha256
  `3609b932cd69fb122ca939fd163d705c5dcea44957adf168fe0bfe6904a481bf` (7,316,816 B)
  — IDENTICAL to Session 60. No new route/endpoint/sink/listener.
- www.ui.com `dpl=14e28755e13bc7084a6570a600b9c496f1fdb121` — IDENTICAL to S60.
- ui.com apex 200; activate.ui.com unchanged (`index-1CNh1WqS.js`).
- unifi.ui.com unauth 302 observed only (not in approved component list; not tested).

## Auth (test-owned Account A)
- Fresh email-OTP login: POST /api/sso/v1/login {user,password} -> 499 UBIC_2FA;
  POST /api/sso/v2/user/self/mfa/email/{id}/send -> 200 otp_prefix FE; maildrop OTP
  -> POST /api/sso/v1/login/2fa -> 200 UBIC_AUTH. GET /user/self -> 200;
  GET /user/self/login/level -> 200 level 2 (time_left 590).

## Novel negative tests (not previously covered: content-type switching)
| Method | Path | Variant | Result |
|--------|------|---------|--------|
| PUT | /api/sso/v1/user/self | form-urlencoded sensitive fields | 415 UNSUPPORTED_MEDIA_TYPE; no change |
| PUT | /api/sso/v1/user/self | multipart sensitive fields (role/is_admin/is_staff/is_superadmin/scopes/account_type/groups/mfa_required) | 204; persisted profile unchanged (all null) — Not Vulnerable |
| PATCH | /api/sso/v1/user/self/settings | form-urlencoded sensitive fields | 415 UNSUPPORTED_MEDIA_TYPE; settings unchanged |
| PATCH | /api/sso/v1/user/self/settings | multipart fields incl. role/is_admin/suspicious_detection/passwordless_enabled=false | 500 generic Django error page; settings unchanged (no persisted change) — not reportable (generic error alone) |

## Outcome
- No new confirmed high-impact vulnerability. `result/confirmed-vuln.txt` unchanged (empty).
- Route ledger unchanged: **72 routes = 58 done / 14 blocked / 0 removed**.
- Pre-existing unresolved items remain unchanged (credentialed CORS needs
  attacker-controlled *.ui.com origin; invite role no pending invite; device token
  unavailable; cloudaccess device IDOR no test-owned device; billing blocked).
- Evidence: `result/client-side/account.ui.com/traffic/session61-build.txt`,
  `result/client-side/www.ui.com/traffic/session61-www-build.txt`,
  `result/server-side/account.ui.com/traffic/session61-probes.txt`.
