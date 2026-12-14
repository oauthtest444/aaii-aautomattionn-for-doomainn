# Session 57 ledger — 2026-12-14T13:44Z (continuation, decision=preserved)

## Build delta: NONE
- `account.ui.com` login references `assets/index-bUTN-Kxd.js`; fetched bundle is
  sha256 `3498a6abe739fa650d429e9a4fe1c6157884ce7af361eaa9c1a80dd685c24745`
  (7,219,204 B) — byte-identical to Sessions 54/55/56 (`account@7.17.0`).
- `www.ui.com` and `ui.com` apex both serve `dpl=d5cc6df7ff8b1e495531d0e542f6d6fef51d20d9`
  (same as the S55 curl-edge deploy), 40 `/_next/static/chunks` scripts, 374,396 B.
- `activate.ui.com` unchanged (S3 SPA, 200).
- No new route / endpoint / sink / listener. Route ledger unchanged:
  **72 routes (57 done / 14 blocked / 1 removed)**.

## Auth (Account A) — re-verified with test-owned creds
- `POST https://sso.ui.com/api/sso/v1/login` (mobile Safari UA, `remember_me:true`)
  -> 499 `{required:"2fa"}` + `UBIC_2FA`; authenticators backup_code + email (active).
- OTP read from Maildrop GraphQL -> `POST /api/sso/v1/login/2fa` -> 200, `UBIC_AUTH`.
- `GET /api/sso/v1/user/self` -> 200 (uuid d8946fad…, `twofa_enabled:true`,
  `passwordless_enabled:true`). No new response field vs S54/S55/S56.

## New tests this session (all negative; not previously in ledger)

1. **www.ui.com unkeyed-header reflection / web cache poisoning — Not Vulnerable.**
   Sent 8 headers (`X-Forwarded-Host`, `X-Forwarded-Server`, `X-Host`,
   `X-Forwarded-Scheme`, `X-Original-URL`, `X-Rewrite-URL`, `X-Forwarded-Prefix`,
   `Forwarded: host=…`) to `https://www.ui.com/?cb<ts>` and grepped the body for the
   unique marker: 0 hits for every header (200 each). `canonical`/`og:url` stay
   `https://ui.com/`. No reflection → no poisoning primitive.

2. **Web cache deception / shared-cache of authenticated responses — Not Vulnerable.**
   - `account.ui.com/` and `/account` -> `200 text/html`, `cache-control: max-age=0`
     (browser-only; not shared-cacheable).
   - `account.ui.com/account.css` -> `403 application/xml` (CloudFront error; no HTML
     stored under a static extension).
   - `sso.ui.com/api/sso/v1/user/self` -> `200 application/json`,
     `cache-control: private, max-age=0, no-cache`, `pragma: no-cache`, `vary: origin`.
   - `account.svc.ui.com/zendesk/tickets` authed -> `200`; same URL unauthenticated ->
     `401 UNAUTHORIZED` (no cached-authenticated response served to anon). No leak path.

3. **Endpoint coverage cross-check.** Parsed the 105 `/api` literals in the current
   bundle and mapped each to its base host. Every in-scope literal
   (`sso.ui.com`/`sso.ubnt.com` prod base, `account.svc.ui.com`,
   `cloudaccess.svc.ui.com`) already exists in `result/inventory/endpoints.md`. The rest
   map to out-of-scope bases (`fabric.svc`, `billing.svc`, `enterprise.svc`, `ues.svc`,
   `umr.svc`, `cap.svc`, `storage.svc`, `ips.svc`, `u5g-api.svc`, `lte-api.svc`,
   `trunking.svc`, `ecomm.svc`) or blocked flows (no MSP membership, no billing customer,
   CAPTCHA). No new in-scope endpoint.

4. **Verification-email link/host poisoning — Not Vulnerable.**
   `POST /api/sso/v1/user/self/email/verify/send` (A at L2) to a test-owned maildrop inbox
   with header `X-Forwarded-Host: s57host.example` -> 204; the delivered "Verify new email"
   message contains a server-generated 6-digit code (no link). Marker absent; asset/host
   URLs hardcoded to `sso.ui.com`/`account.ui.com`. No Host-header influence, no
   token-in-URL/referrer leak. Post-test `/user/self` email unchanged (no email change applied).

## Prior unresolved items — unchanged, not re-tested (dedupe)
- Credentialed CORS on `sso.ui.com`/`cloudaccess.svc.ui.com` requires an
  attacker-controlled `*.ui.com` origin; none found (S22/S25/S55).
- Invite `?role=` escalation (VULN-20261114-001) needs a pending invitation; test account
  has none.
- Device-login `token/login` needs a server-issued device token; none available.
- Passkey/WebAuthn, Zendesk HTML self-XSS, avatar-by-UUID (Low), support-file IDOR,
  `is_mfa_email_reset_opt_out` low mass assignment (VULN-20261212-001) — all previously
  documented/tested.

## State / outcome
- No account state changed; no write tests this session.
- No confirmed high-impact finding; `result/confirmed-vuln.txt` unchanged (empty).
- No Discord notification (operator note requires a confirmed vuln; none met AGENTS.md §9).
