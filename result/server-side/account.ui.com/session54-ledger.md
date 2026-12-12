# Session 54 — server-side ledger (2026-12-12)

Auth context: fresh Account A email-OTP login.
- POST https://sso.ui.com/api/sso/v1/login {"user":"tan.tiger5564@maildrop.cc","password":***}
  -> 499 {"required":"2fa", ...} + HttpOnly .ui.com UBIC_2FA cookie.
  (Response again returns session user UUID + authenticator metadata — known excluded Low.)
- OTP read from maildrop for tan.tiger5564 -> POST /api/sso/v1/login/2fa {"token":"<otp>"}
  -> 200; UBIC_AUTH issued; GET /user/self -> 200 (level L2, time_left ~586s).

Prior-work note: mass assignment on PATCH /user/self/settings and PUT /user/self was already
tested in S16/S40 (settings: twofa_enabled/is_verified/role/roles/is_admin/accounts persisted
posture unchanged; /user/self: scopes/account_type/is_staff/groups/mfa_required/is_superadmin
ignored). This session only probed the NEW/remaining server-managed fields, one at a time.

## Probes (PUT /api/sso/v1/user/self, L2, JSON)

Baseline /user/self relevant fields:
  is_mfa_email_reset_opt_out=false, session_ttl_seconds=2592000,
  trusted_session_ttl_seconds=31536000, twofa_enabled=true, is_verified=true,
  default_mfa=<email authenticator id>, default_address=<address id>, uuid=<A>

1) PUT {"is_mfa_email_reset_opt_out":true,"session_ttl_seconds":100,
        "should_prompt_passkey_creation":false,
        "passkey_creation_window_seconds":999999,
        "uuid":"00000000-0000-0000-0000-000000000000"} -> 204
   Re-read: is_mfa_email_reset_opt_out TRUE (changed), session_ttl_seconds 100 (changed),
   uuid unchanged, should_prompt_passkey_creation/passkey_creation_window_seconds absent.
   -> is_mfa_email_reset_opt_out is server-managed (0 occurrences in SPA bundle) yet
      accepted+persisted. See finding VULN-20261212-001 (Low, excluded).
   -> session_ttl_seconds is an INTENDED user setting: the bundle lists it in the profile
      save field set (_ct=['first_name','last_name','email','username','session_ttl_seconds'])
      and renders a dedicated SECURITY settings dropdown -> NOT mass assignment.
   Reverted immediately: PUT {"is_mfa_email_reset_opt_out":false,
      "session_ttl_seconds":2592000} -> 204; re-read confirmed false/2592000.

2) PUT {"trusted_session_ttl_seconds":315360000} -> 400
   {"trusted_session_ttl_seconds":["must be between 86400 and 31536000."]}
   -> validated bounded user setting (max = default 1 year). No arbitrary extension.

3) PUT {"twofa_enabled":false} / {"is_verified":false} / {"default_mfa":...} /
   {"default_address":"0000..."} -> 429 RATE_LIMITED (per-endpoint write rate limit
   after the above writes). Not re-tested further this session to respect rate limits.
   Prior S40 established twofa_enabled/is_verified are not effectively changed.

## Status
- No auth bypass, cross-account IDOR/BOLA, or privilege escalation.
- One Low, self-only mass-assignment of a server-managed flag (is_mfa_email_reset_opt_out),
  documented and excluded from confirmed-vuln (not XSS/CSTI/IDOR/BAC/open-redirect with
  external impact; no cross-user effect demonstrated).
- Account state restored (is_mfa_email_reset_opt_out=false, session_ttl_seconds=2592000).
