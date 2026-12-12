# VULN-20261212-001 — Mass assignment of server-managed `is_mfa_email_reset_opt_out` on PUT /api/sso/v1/user/self

- Status: Confirmed (Low / Informational) — **excluded from `confirmed-vuln.txt`**
- Type: Mass assignment (server-only account field writable by client)
- Asset: https://sso.ui.com/api/sso/v1/user/self
- Authentication: test Account A, assurance level 2 (L2)
- Discovered: Session 54, 2026-12-12 (UTC)
- Confirmed-vuln.txt: excluded — not XSS/CSTI/IDOR/BAC/open-redirect with external impact;
  self-only flag, no cross-account or privilege impact demonstrated. Per AGENT.md §9.

## Summary
`PUT /api/sso/v1/user/self` accepts and persists the account-level boolean
`is_mfa_email_reset_opt_out`, which is **not** part of the SPA's editable profile field
set (0 occurrences in the 7.17.0 bundle). The server therefore applies a broader
"update self" serializer than the client supports. An authenticated user at L2 can flip
this server-managed MFA-email-reset preference directly. Impact is self-scoped and the
security effect of the flag is not externally observable, so this is informational only.

By contrast, `session_ttl_seconds` and `trusted_session_ttl_seconds` (which also look
server-managed) are **intended** user settings: the bundle exposes `session_ttl_seconds`
in the profile save list and a SECURITY settings dropdown, and the server enforces
`trusted_session_ttl_seconds` within 86400–31536000. Those are not findings.

## Reproduction (harmless, test account only)
1. Authenticate Account A (password -> 499 -> email OTP -> 200 -> `UBIC_AUTH`, level L2).
2. Baseline: `GET /api/sso/v1/user/self` -> `"is_mfa_email_reset_opt_out": false`.
3. `PUT /api/sso/v1/user/self` (Origin: https://account.ui.com, Content-Type: application/json)
   body `{"is_mfa_email_reset_opt_out": true}` -> **204**.
4. `GET /api/sso/v1/user/self` -> `"is_mfa_email_reset_opt_out": true` (persisted).
5. Revert: `PUT {"is_mfa_email_reset_opt_out": false}` -> 204 (restored).

## Evidence
- `evidence/session54-mass-assignment.txt` (requests/responses, bundle grep counts).
- Bundle check: `is_mfa_email_reset_opt_out` = 0 occurrences in
  `assets/index-bUTN-Kxd.js`; `session_ttl_seconds` present in
  `_ct=['first_name','last_name','email','username','session_ttl_seconds']`.

## Impact
Low. A user can alter their own account's MFA-email-reset opt-out flag outside the UI.
No cross-user, cross-tenant, or privilege boundary is crossed; no account-takeover path
was demonstrated. Recorded for completeness, excluded from the notification ledger.

## Remediation
Use an explicit allow-list serializer for self-update that matches the client's editable
fields (`first_name,last_name,email,username,session_ttl_seconds,language,time_format,
theme,temperature_unit,newsletter`) and mark all other returned fields read-only.

## Tested at
2026-12-12T09:2xZ (UTC). Account state reverted after testing.
