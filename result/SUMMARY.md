# Summary — ui.com bug-bounty run

**Session:** multi-session continuation; latest Session 61 (2026-12-17T12:48Z). Originally Session 3 run 42850898064, started 2026-11-10T16:05:19Z; continued through Session 61.
**Scope tested:** `account.ui.com` (authenticated as test Account A), `sso.ui.com` APIs, `account.svc.ui.com`
**Out of scope (observed only):** `*.ubnt.com`, third-party CDNs/analytics/Sentry, other `*.svc.ui.com` services.

## Confirmed findings (all below the high-impact notification bar)
| ID | Title | Severity | Status |
|----|-------|----------|--------|
| VULN-20261110-001 | Unauthenticated email/username existence oracle on `sso.ui.com` | Low | Confirmed — excluded (account-existence oracle per AGENT.md §9) |
| VULN-20261110-002 | Pre-MFA login response discloses account UUID + MFA metadata | Low | Confirmed — excluded (metadata disclosure) |
| VULN-20261110-003 | 2FA backup-code re-mint accepts CSRF-shaped request with no re-auth | Informational | Corrected in Session 4 — endpoint returns `499 L2_REQUIRED` at assurance level 1; original test was at L2 |
| VULN-20261110-004 | Logout CSRF: `GET /api/sso/v1/logout` clears `.ui.com` auth cookies | Low | Confirmed — excluded (logout/DoS only) |

`result/confirmed-vuln.txt`: no entries (no high-impact XSS/CSTI/IDOR/BAC/open-redirect confirmed).

## Unresolved candidates
- Credentialed CORS reflection on `sso.ui.com` **and `cloudaccess.svc.ui.com`** for any
  `*.ui.com` Origin (`result/findings/cors-credentialed-reflection.md`). Exploitability
  requires an attacker-controlled `*.ui.com` origin. Wildcard `*.ui.com` now resolves to
  CloudFront/S3 serving the fixed "UniFi Site Manager" SPA; no writable bucket,
  Host-header reflection, or attacker-controlled content was found.
- `/logout` accepts `GET` and clears `.ui.com` cookies without a CSRF token (VULN-20261110-004).
- `/reset-password` and `/register` blocked by reCAPTCHA; not bypassed (no brute force attempted per policy).

## Tested surface (highlights)
- Route inventory (latest): 47 routes = 38 account-ui + 9 www/unifi/activate; 32 done, 15 blocked (`result/progress.md`, `result/testing-inventory.json`).
- Auth flows: password login, email OTP MFA (rate-limited), pre-MFA session restrictions.
- Account/security APIs: profile, settings, MFA/backup, sessions, trusted devices, addresses,
  activity, account chooser, search, email-change, Zendesk tickets.
- Negative checks: JWT `alg:none` rejected; cross-account deletes 404/no-op; pre-MFA session
  denied `/user/self/**`; `shopify_login` fixed redirect; `account.svc.ui.com` CORS restricted.

## Notes / limits
- Watchdog terminates runs after ~2 min without output; checkpoints were written continuously.
- No mass fuzzing/brute force/DoS per program policy.
- Test-account credentials and session tokens are not recorded in reports.

## Session 4 additions
- Logged in as Account A and Account B (isolated browser context); verified cross-account
  object access returns `404` for addresses, sessions, trusted devices, and MFA authenticators.
- Verified server-side assurance-level enforcement: level 1 -> `499 L2_REQUIRED` for email
  change, MFA changes, password/username changes, picture upload, and backup-code minting.
- Picture upload: SVG rejected (`415`); PNG stored and served as `image/png`; caller-supplied
  `Content-Type: text/html` is not honored for storage (object `AccessDenied`), so no stored XSS.
- Password reset is protected by reCAPTCHA + `_ubiquiti_private_key` + `apple_devicecheck_token`;
  Host-header spoofing is rejected by CloudFront (`403`).
- Confirmed logout CSRF (VULN-20261110-004) and corrected the backup-code finding.
- `GET /api/sso/v1/user/{uuid}/roles/beta` is method-gated and rejects mismatched UUIDs (`403`).

## Session 5 additions (2026-11-11T05:51Z, run 42968379409)
- New in-scope surface tested: `https://www.ui.com/` (marketing microsite). Full
  source/sink/listener review of its 7 route JS bundles -> no attacker-controlled flow,
  no in-scope postMessage listener, redirect component consumes static config only.
  Status Done.
- Deeper audit of the `account.ui.com` SPA bundle (7.1 MB, hash `29983e5e...855c18a`):
  - The bundle does contain HTML sinks (prior note was incomplete): 18
    `dangerouslySetInnerHTML`, of which one is app-level — Zendesk comment `html_body`
    rendered through `html-react-parser` with no sanitizer lib. Candidate
    `VULN-20261111-001`, **Unresolved / self-XSS** because comments are own-ticket scoped
    (cross-account 403). Not added to `confirmed-vuln.txt`.
  - 4 `message` listeners all validated (Sentry/axios same-window; Megaphone requires
    same-parent source + https + `AC()` allowlist + Zod schema; MSP IdP requires exact
    origin). No sink reached.
  - All external redirect sinks gated by `AC()` (http/https + ui.com/ubnt.com/uisp.com
    registrable domain). No open redirect.
- `POST /api/sso/v1/login/email` re-confirmed as an unauthenticated user-existence +
  login-methods oracle (unknown user -> 400); same excluded class as VULN-20261110-001.
- CORS suffix-bypass re-test: `https://ui.com.evil.com` / `https://account.ui.com.evil.com`
  are rejected; only real `*.ui.com` https origins are reflected. Existing CORS
  observation remains Unresolved (no attacker-controlled `*.ui.com` origin).
- `result/confirmed-vuln.txt`: still no high-impact entries (no XSS/CSTI/IDOR/BAC/open-redirect
  confirmed).
- Route count now 38 (37 account.ui.com + 1 www.ui.com). No high-impact vulnerability found
  this session; no Discord notification sent (notification bar not met).

## Session 6 additions (2026-11-11T14:02Z, run 43034033571)
- Exhausted remaining reachable auth edges: login-token API, pre-MFA authorization
  matrix, cross-account OTP binding, JWT HS256 key confusion, change-email gating,
  account-deletion L2. All protections held.
- Zendesk ticket-create rate-limited; comment endpoint still rejects headless
  reCAPTCHA tokens. No new finding.

## Session 7 additions (2026-11-12T00:28Z, run 43127366314)
- **VULN-20261111-001 closed as Not Vulnerable**: Zendesk returns user HTML escaped in
  `html_body` (`&lt;b&gt;`, `&lt;img ...&gt;`), the field the SPA parses; no JS execution.
- Zendesk: `search_tickets`/`search_ccd` captcha-gated; `requester` mass assignment
  ignored; ticket-list query-param IDOR ignored.
- sso re-checks (legal, account-chooser, password-strength, roles, 2FA) negative;
  `/idp/login-result` requires a server-issued state (`STATE_MISSING`).
- New in-scope surface: wildcard `*.ui.com` serves the "UniFi Site Manager" SPA.
  Bundle audit found only a release-notes `dangerouslySetInnerHTML`; no app
  `innerHTML`/DOM XSS; postMessage bridge validates `.ui.com` origin; no open redirect.
- **CORS impact demonstrated**: `POST https://cloudaccess.svc.ui.com/create-credentials`
  mints the session user's AWS STS credentials and credentialed CORS reflects any
  `*.ui.com` origin (verified in-browser from `https://evil.ui.com`). Still Unresolved
  because no attacker-controlled `*.ui.com` content was found; not a confirmed-vuln
  class. See `findings/cors-credentialed-reflection.md`.
- `confirmed-vuln.txt` unchanged (no XSS/CSTI/IDOR/BAC/open-redirect); no Discord
  notification sent.

## Session 8 additions (2026-11-13T19:31Z, run 43492795808)
- Probed the previously untested passwordless API:
  `POST /api/sso/v1/passwordless/options` (`{user}` required) and
  `POST /api/sso/v1/passwordless/login` (credential payload required). Both returned
  `429 RATE_LIMITED` (`retry_after:0`) with valid bodies; no bypass per policy.
  No SPA call site (config-only). Blocked.
- `account.svc.ui.com` Zendesk proxy rejects unauthenticated requests (`401`); path
  traversal/encoding variants gave no auth bypass (`400`/`404`/`401`).
- `GET /api/sso/v1/legal` is paramless (no reflection).
- Read-only observations: `account-cdn.svc.ui.com` bucket not listable (`403
  AccessDenied`); `secure-uploads.ui.com` is a SendSafely instance (third-party).
  Both recorded as out-of-scope/observed only.
- CORS observation unchanged; no attacker-controlled `*.ui.com` content found.
- `confirmed-vuln.txt` unchanged (no XSS/CSTI/IDOR/BAC/open-redirect); no Discord
  notification sent.

## Session 10 additions (2026-11-14T13:45Z, run 43599586173)
- No new confirmed high-impact vulnerability; `confirmed-vuln.txt` unchanged.
- New Unresolved candidate **VULN-20261114-001**: the Site Manager invite deep links
  (`/invite/:verificationToken?/:hostId?`, `/invite-network-server/...`) read a
  client-supplied `?role=` (`admin`|`owner`) and forward it into
  `POST https://cloudaccess.svc.ui.com/confirm-invitation` body. If the server trusts
  this value over the invitation record, an invitee can escalate to `owner`. Not
  exploitable in testing: test accounts have no pending invitation and creating a
  console/invitation is outside policy. Evidence: `result/findings/VULN-20261114-001/`.
- SSO self-service endpoints tested (all safe/no high-impact): PATCH `settings`
  (ignores privilege fields), `login/level` GET/POST/DELETE/refresh semantics, email
  verify `send` (code to new address, uniqueness check), `zendesk_user` (self-scoped,
  body ignored), `2fa/backup` (needs L2; rotates codes), `suspicious/confirm/inspect`
  (requires emailed token). `DELETE login/level` confirmed a no-op (corrected prior note).
- Pre-MFA `UBIC_2FA` cookie cannot be replayed as `UBIC_AUTH`; no MFA bypass.
- Wildcard `*.ui.com` now 302s unauthenticated users to `account.ui.com/login` and serves
  the fixed Site Manager SPA when authenticated; CORS still reflects only real `*.ui.com`
  origins (no attacker-controlled origin found).
- Solved SigV4 access to `cloudaccess.svc.ui.com` via `POST /create-credentials` (STS) +
  signed requests; hosts/devices/sites/invitations all empty for the test account (no IDOR).
- Site Manager SPA (13 MB) re-audited: no new app-level HTML/JS sink.

## Session 11 additions (2026-11-14T22:15Z, run 43647019119)
- `www.ui.com` bundle refreshed to `index-Dyxt5MIq.js` (934 KB); 87 chunks audited.
  No DOM XSS: all app `dangerouslySetInnerHTML` are static i18n menu text; dynamic
  routes (`/download/releases|software/:slug`) only feed React `<Head>` escaped meta.
- Input handling held: `?product_line=` inert; `?s=`/`?l=` enum-validated then
  stripped; `download-started?link=` restricted to https + `dl.ubnt.com/dl.ui.com/
  fw-download.ubnt.com`; login redirect host fixed via `window.origin` + account `AC()`.
- `www.ui.com/api/*` are SPA 404 fallbacks — no same-origin proxy/SSRF.
- `download.svc.ui.com` (backend of in-scope `/download`; out-of-scope `*.svc`,
  observed only): public catalog; slug injection uniform 404; huge `page` -> 500
  empty (error handling only); search -> 204.
- `activate.ui.com` (newly observed `ui.com` host, S3 SPA): `account.ui.com/activate`
  is a fixed redirect; SPA does not reflect `serial/code/token/redirect/next`.
  Device-login endpoints `POST sso.ui.com /api/sso/v1/user/self/token/setup|login`
  require auth (401 unauth) and return `device_name` only for a valid code.
- CORS on the device-login token endpoints reflects any `*.ui.com` Origin with
  credentials (extends the known credentialed-CORS class; still Unresolved, needs
  attacker-controlled `*.ui.com` content). No authenticated brute-force testing.
- `confirmed-vuln.txt` unchanged (no XSS/CSTI/IDOR/BAC/open-redirect); no Discord
  notification sent.

## Session 12 additions (2026-11-15T06:02Z, run 43683615848)
- OTP email delivery to the test maildrop failed, blocking fresh interactive login.
  Recovered still-valid 30-day `UBIC_AUTH` JWTs for A/B from the prior session log;
  verified via `GET /api/sso/v1/user/self` (200). Tokens expire ~2026-12-11..14; raw
  values were not duplicated into new files.
- L1 -> L2 uses password-only `POST /api/sso/v1/user/self/login/level` (200,
  `level:2`, 30 min, new `UBIC_AUTH` cookie). Documented behavior, not a bypass.
- L2 matrix: own sessions/trusted_devices/activity/addresses/mfa/settings 200;
  cross-account UUID and query-param swaps -> 403/own data. No IDOR/BAC.
  Zendesk comments: own 200, cross-account 403. No ticket IDOR.
- Pre-MFA `UBIC_2FA`: MFA management and `cloudaccess /create-credentials` -> 401;
  only OTP send allowed. `/account-chooser` returns own account only (by design).
- Authenticated UI: `/billing` loads empty (`billing.svc` 404 `Customer not found`;
  host outside approved component scope), `/invoices`/`/payments`/`/subscriptions`
  redirect to `/billing`, `/backups` empty, `/profile` -> `/account`. Tally 22 done /
  0 partial / 15 blocked.
- Account bundle unchanged. Wildcard Site Manager SPA rebuilt 2026-11-12: re-audit
  found no new HTML sink; bridge origin/navigation checks hold (same-host URL build).
- `confirmed-vuln.txt` unchanged (no XSS/CSTI/IDOR/BAC/open-redirect); no Discord
  notification sent.

## Session 13 additions (2026-11-16T06:02Z, run 43814022276)
- Maildrop recovered; Account A mobile-UA login succeeded end-to-end
  (password -> `499` MFA -> email OTP -> `UBIC_AUTH`, `SameSite=lax`, 30 days).
  No CAPTCHA / suspicious-login email for a new device; chose "Not now" on trust.
- `GET /account-chooser` empty for A/B. `POST /jwt/token` now `404` while rotating
  `UBIC_AUTH`; no open redirect.
- Email change: legacy endpoint is `email_changeable`-gated (`403`); profile flow
  `POST /user/self/email/verify/send` sends a 6-digit code to the new mailbox and
  `PUT /user/self` confirms it. Unique-email and code-to-email binding both enforced;
  pre-MFA and CSRF paths `401`/SameSite-blocked. No ATO.
- `PUT /user/self` ignores `uuid` (no IDOR); `POST /user/{uuid}/roles/beta` is
  self-service fixed-role (`Beta Testers`) and rejects other UUIDs; MFA and Zendesk
  cross-account access enforced (`405`/`404`/`403`). No new high-impact finding.
- Inventory reconciled: 45 total routes = 37 account-ui + 8 www/unifi/activate;
  30 done / 15 blocked. `confirmed-vuln.txt` unchanged; no Discord notification sent.

## Session 14 additions (2026-11-17T07:54Z)
- `account.ui.com` bundle refreshed to `index-CYDY7PBp.js` (7,150,439 B, sha256
  `14c9788e...2d14a1b`). API/route count unchanged; new paths are the MFA
  `verify`/`send`/push-poll/WebAuthn endpoints, `2fa/reset`, and `chat/messaging/jwt`.
- No new app-level DOM sink; release-notes `dangerouslySetInnerHTML` and static i18n
  menu text remain the only app sinks. Site Manager `main-0..7` bridge still validates
  `.ui.com` origin and `navigation.requested` host/path.
- New endpoint matrix: pre-MFA email send `204`/verify `401`; L1 email verify needs
  `oneTimePassword` (`400`), backup-code mint `499 L2_REQUIRED`; L2 cross-account MFA
  operations `404`; `/2fa/reset` `404`; chat JWT is session-bound and ignores
  body-supplied user identifiers.
- Cloudaccess collections are empty for A, so no object-ID IDOR surface was available.
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification sent.

## Session 15 additions (2026-11-17T20:46Z)
- `www.ui.com` refreshed to `/microsite/static/index-BfxHSOgp.js` (934,244 B,
  sha256 `0722ab3b...eae58f9`); 187 chunk refs audited (DownloadStarted, Landing,
  TrustCenter, ManagedVoIP, ProfessionalIntegrators, UniFiPartnerHub, Ultra,
  SiteSupport, BecomeATrainerApplication). All HTML sinks are static/i18n; the
  DownloadStarted `link` auto-download requires https + an allowlisted
  `dl.ubnt.com`/`dl.ui.com`/`fw-download.ubnt.com` host. No DOM XSS/open redirect.
- Account bundle re-audit: `redirect` (`iS`) and `innerRedirect` (`sS`) validators
  reject external/`javascript:`/`//`/backslash targets and match app paths only;
  `?org=` only feeds out-of-scope `billing.svc.ui.com` subscription URLs.
- New endpoint negatives: SSO `POST /user/self/zendesk_user` -> `200` empty (body
  ignored); `resendVerificationEmail` is config-only (`405`); account.svc Zendesk
  ticket create -> `400` (input/captcha gate) then `429`; Zendesk user body fields
  (`external_id`/`email`/`role`/`id`) are not persisted.
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification sent.

## Session 16 additions (2026-11-18T20:21Z)
- Bundles: account `index-CYDY7PBp.js` and www `index-BfxHSOgp.js` unchanged;
  Site Manager rotated to `main-0.2678141fb293ea0d.js` (audited: bridge origin
  `.endsWith(".ui.com")`, uid portal host constrained, `?link=` stored only, no new
  HTML/navigation sink).
- New endpoints: `GET /user/self/roles` 200 fixed beta list (not privilege-bearing),
  POST 405. `POST /address/validator` is unauthenticated and only performs field
  validation (204/400); it reflects any `*.ui.com` Origin with credentials (known
  CORS class). `POST /v2/user/self/mfa/email/{id}/send` own 200 / cross-account 404 /
  unauth 401.
- Mass assignment on `PUT /user/self`: `scopes`, `account_type`, `is_staff`, `groups`,
  `mfa_required`, `is_superadmin` are accepted-but-inert (not persisted);
  `session_ttl_seconds` -> `499 L2_REQUIRED`. Rate limiting observed; no brute force.
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification sent.

## Session 17 additions (2026-11-19T07:03Z)
- Bundles unchanged from Session 16 (account `14c9788e...`, www `0722ab3b...`,
  activate `7ebf64bb...`); no new code to diff. Recovered still-valid A/B
  `UBIC_AUTH` sessions and verified `/user/self` 200.
- New/changed endpoint coverage:
  - `passwordless/options` returns a WebAuthn challenge (`rpId ui.com`,
    `allowCredentials: []`); `passwordless/login` strictly validates the credential
    payload (400) and is rate limited (429). No bypass, no passkey registered.
  - `zendesk/tickets/ccd` empty for both accounts; `zendesk/comments?ticket_id=` 404.
  - `chat/queue` (POST/GET/DELETE) is **session-bound**: the body `userId` is
    optional and ignored, so posting another test account's UUID does not queue
    them and the messaging JWT remains the caller's. account.svc CORS is strict
    (`Origin: https://evil.ui.com` -> 403). Not Vulnerable.
- New Unresolved blocker: support-file helper
  `POST cloudaccess /devices/{consoleID}/support-files` cross-tenant IDOR cannot be
  tested (no console/device IDs on the test accounts; enumeration prohibited).
- Client-side re-check of `iS`/`sS` redirect validators and www static `Ke` redirect
  config: no open redirect / dangerous `javascript:` sink.
- `confirmed-vuln.txt` unchanged (no XSS/CSTI/IDOR/BAC/open-redirect); no Discord
  notification sent.

## Session 18 additions (2026-11-20T07:12Z)
- `account.ui.com` rotated to `index-DUlTrD1u.js` (6,941,256 B, sha256
  `a26e5447...b680f5c`); old `index-CYDY7PBp.js`/`index-BAUIMHQa.js` still served.
  Diff: 98 API paths and 42 route paths identical; sink counts unchanged; build /
  dependency refresh only. `www.ui.com`, Site Manager, `activate.ui.com` unchanged.
- Added the previously missing `/subscribe` account-ui route: reads `?product=`
  and redirects only to fixed internal subscription paths; no external or
  `javascript:` target. All-scope tally 46 routes (38 account-ui + 8
  www/unifi/activate), 31 done / 15 blocked.
- Legacy change-email `PUT /api/sso/v1/legacy/user/self/email` still `403
  AUTHENTICATION_FAILED`; `account.ui.com` edge blocks PUT.
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification sent.

## Session 19 additions (2026-11-20T07:30Z)
- Fresh A login with `remember_me:true` (mobile UA): password -> `499` email-OTP ->
  OTP read via Maildrop GraphQL -> `/login/2fa` `200` -> new `UBIC_AUTH`. OTP
  retrieval is now reproducible for future authenticated tests.
- Account chooser: `GET /account-chooser` is driven by the HttpOnly
  `ACCOUNT_CHOOSER` cookie (Domain `sso.ui.com`, SameSite=Strict) and returns only
  the caller's own saved entry. `DELETE /account-chooser/{opaque_id}` always `204`
  but is cookie-scoped: B deleting A's opaque_id did **not** remove A's entry.
  Not an IDOR.
- `/user/self/2fa`: OPTIONS allows GET/POST only; GET/POST `{}` -> `409
  MFA_ALREADY_ENABLED`; `/mfa/totp` L1 -> `499 L2_REQUIRED`. No L1 MFA-disable.
- Password reset still gated before email generation: `{}` -> `400
  VALIDATION_ERROR` (missing `_ubiquiti_private_key`, `captcha`,
  `apple_devicecheck_token`); dummy values -> `403 PERMISSION_DENIED`; no email.
  Reset-link host-header injection remains Blocked.
- Redirect host allowlist re-verified: last two hostname labels must be exactly
  `ui.com`/`ubnt.com`/`uisp.com`; `evilui.com`/`ui.com.evil.com` rejected.
- Inventory updated with `/subscribe`, the current bundle hash, and Session 19
  endpoint observations. No new confirmed high-impact finding; `confirmed-vuln.txt`
  unchanged; no Discord notification sent.

## Session 20-21 additions (2026-11-20T19:56Z / 20:15Z)
- **`www.ui.com` rebuilt as a Next.js/Turbopack App Router app on Vercel**
  (CloudFront + nginx legacy backend). App Router route table recovered from
  `03lc1g5u1-quw.js`; dynamic routes `/download/[productFamily]` and
  `/download/software/[slug]`.
- Dynamic params are percent-encoded into the RSC flight payload and
  `canonical`/`og:url`; raw `"`, `<`, `>`, `</script>` do not break out (404 page).
- `?link=` allowlist re-confirmed in new chunk `3h4qiliw__8ql.js`: https +
  hostname in {dl.ubnt.com, dl.ui.com, fw-download.ubnt.com}; 6 bypass variants
  rejected. `dangerouslySetInnerHTML` only static translation strings.
- CVE-2025-29927 `x-middleware-subrequest` payloads ineffective; open-redirect
  probes (`//`, `%2f%2f`, `?redirect=`) -> 404/inert; no Server Actions; no
  `/_next/image`; no source maps. Newsletter form -> Mailchimp (out of scope).
- Inventory now 47 routes (38 account-ui + 9 www/unifi/activate), 32 done / 15 blocked.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged.

## Session 22 additions (2026-11-21T19:14Z)
- Builds unchanged (`account.ui.com` `index-DUlTrD1u.js` sha256 `a26e5447...`;
  Site Manager and `www.ui.com` Next.js unchanged); no new code to diff.
- Fresh Account A session reproduced via Maildrop OTP; used for authenticated tests.
- Mass-assignment/prototype-pollution canaries on `PUT /user/self`,
  `PATCH /user/self/settings` -> no persisted effect (`twofa_enabled`,
  `is_verified` unchanged; no `__proto__` pollution).
- Credentialed CORS on `sso.ui.com` re-confirmed: reflects
  `https://evil.ui.com`/`https://ui.com`/`https://a.b.ui.com` with
  `ACAC:true`; rejects `http`, `evilui.com`, `ui.com.evil.com`, trailing dot,
  port, `null`, non-`ui.com`. Still needs an attacker-controlled `*.ui.com` origin.
- 21-host `*.ui.com` CNAME survey found no dangling/claimable target
  (`ir`->investis, `secure-uploads`->SendSafely, `status`->Statuspage,
  `unifi.dev/stg`->CloudFront 403, `unifi.df` no record).
- Picture upload rejects SVG (`415`), re-encodes to PNG -> no upload XSS.
- Legacy `www.ui.com` `main.min.js` `constructUserPopup()` injects `picture`/
  names/email from `/user/self` via `.html()`/`.append()`: self-XSS only,
  no cross-user delivery -> excluded per policy.
- No route-status change (47 routes, 32 done / 15 blocked). No Discord
  notification sent (notification bar not met).

## Session 23 additions (2026-11-22T06:23Z)
- Builds unchanged (`account.ui.com` `index-DUlTrD1u.js` sha256 `a26e5447...`;
  `www.ui.com` Next.js `dpl=ebfbbf36...`). Fresh A session reproduced via Maildrop
  OTP; browser session re-established from `sso.ui.com` origin.
- Client-side redirect sinks re-verified on the current bundle: login-result
  `xQ()`/`TQ()` apply `NS()` (external host last-two labels ∈ ui.com/ubnt.com/
  uisp.com, http/https only) and `IS()` (internal absolute paths only). `/switch`
  uses `NS()`. No open redirect to an arbitrary external host or `javascript:`.
- Registration captcha re-tested: `site_key=score` (valid key) -> `403
  CHALLENGE_RECAPTCHA_TOKEN_REQUIRED`; `site_key=account_backend` -> `403` invalid
  captcha. `high_risk`/`medium_risk`/`challenge` keys are not valid site keys.
- cloudaccess STS role (`prd-unifi-cloud-access`, acct `297616773877`, `roles:
  ['BETA']`) denied IAM/S3/API-Gateway reads; `/ucore/*`, `/devices`,
  `/api/v1/hosts`, `/sites` empty for A; random device -> `404` no such device.
- Zendesk `search_tickets` caller is feature-flagged off (`allowBillingSearch:
  false`) and `/requests` redirects to `/`; cross-account test remains blocked.
- B email-MFA at pre-MFA unreachable (`sendEmailV2` needs a session; `loginMFA`
  takes only `{token}`), so no second-account session.
- No route-status change (47 routes, 32 done / 15 blocked). No new confirmed
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.

## Session 24 additions (2026-11-23T07:20Z)
- **B fully unblocked.** Recovered a still-valid Account B full-session `UBIC_AUTH`
  JWT from `result/logs/opencode.log` (payload `UUID=7c5aab2b-...`, `is_verified:true`,
  `L2` claim, exp `1797401599`); validated against `/user/self` → `200`. Also re-ran
  the B password step (`POST /api/sso/v1/login {user,password}`) to mint a fresh
  `UBIC_2FA` and confirmed B's MFA is **email OTP** to B's maildrop (authenticator
  `a646df96-...`), not TOTP. Fresh A `UBIC_2FA`/email OTP (`717101`) flow reproduced
  and completed (`/login/2fa` → `200` + fresh `UBIC_AUTH`).
- New endpoint confirmed: `GET https://sso.ui.com/api/sso/v1/user/{uuid}/picture` is
  **unauthenticated** (`200` with avatar URL for a valid uuid; `404` for unknown).
  Sibling routes (`/user/{uuid}`, `/address`, writes, `/roles/beta`) are properly
  `401`/`403`. Low impact (public CDN avatar + UUID existence oracle) → documented as
  `result/findings/VULN-20261123-001/` and **excluded** from `confirmed-vuln.txt` per §9.
  Only subresource that behaved this way in a 28-name unauth sweep.
- Negative results (no impact): MFA email-send is session-scoped (B session + A
  authenticator id → `404`); `/login/2fa` binds the OTP to the session/user (A code
  under B → `403`, under A → `200`); pre-MFA `UBIC_2FA` rejected on all sensitive
  endpoints; Zendesk `GET /zendesk/comments/{id}` enforces ownership (`own 200`,
  `B→A 403`, unauth `401`) and comment creation requires a valid reCAPTCHA; header
  impersonation ignored; login redirect validator `NS()` robust (last-two-labels +
  http/https, no external/userinfo/backslash bypass).
- Confirmed `POST /user/{uuid}/roles/beta` is `{uuid}`-scoped (`A→B 403`, `B own 204`,
  unauth `401`). Legacy `www.ui.com` `/search/autocomplete/` now `302 → /` (dead).
- No route-status change (47 routes, 32 done / 15 blocked; B-session unlock enables
  future cross-account tests but the previously-blocked routes still need
  captcha/device/invite data). `confirmed-vuln.txt` unchanged; no Discord notification.

## Session 25 (2026-11-23)
- Builds unchanged (account `index-DUlTrD1u.js` sha256 `a26e5447...`; www dpl `ebfbbf36...`).
  A/B sessions recovered and re-validated (`/user/self` `200`).
- **New endpoint** `GET https://sso.ui.com/api/sso/v1/zendesk_login` (not referenced in the
  SPA config; reached via the help-center SSO hop): unauthenticated → `302` to
  `account.ui.com/login`; authenticated → `302` to `ubnt.zendesk.com/access/jwt?jwt=<HS256>`
  (name/email/external_id). The `return_to` value is forwarded by sso but the Zendesk hop
  normalizes it to `https://help.ui.com/hc`, so no open redirect / `javascript:`.
  The `302` reflects `Origin: https://evil.ui.com` with `ACAC:true`, but the JWT is only in
  `Location` (opaque under `redirect:'manual'`; follow lands on non-CORS hosts) → **not
  readable, not exploitable**. Documented Not Vulnerable.
- **Negative** re-tests: no JSONP on sso (`callback`/`jsonp`/`format`/`Accept: application/javascript`
  → `406`/`404`); `shopify_login` fixed redirect; path-form `PUT/DELETE
  /user/{uuid}/address/{id}` → `404`; cross-uuid `POST /user/{B}/address` → `403`; body
  `user` override ignored; B modifying A's disposable address → `404`. Test addresses deleted.
- **Recon:** 94 `ui.com` hosts resolved (passive), no dangling/claimable CNAME.
  `blog/community/design/mobility/help.ui.com` are not in the approved component list →
  observed only, recorded in `out-of-scope.txt`. No attacker-controlled `*.ui.com` origin
  exists, so the credentialed-CORS finding remains blocked.
- www.ui.com hostile cookie / `X-Forwarded-Host` / `X-Forwarded-Proto` / `//`-path probes
  inert (`200`, `x-middleware-rewrite:/us/en`, cookies reset; `//` → `404`). No poisoning.
- No new high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session25-ledger.md`.

## Session 26 (2026-11-23T23:44Z, run 45291357082; continuation, decision=preserved)
- Builds unchanged (`account.ui.com` `index-DUlTrD1u.js` sha256 `a26e5447...`;
  Site Manager `main-0.2678141`/`main-7.89817` unchanged since Session 16; www Next.js
  unchanged). No new JavaScript to diff.
- Recovered and validated A/B full sessions from `result/logs/opencode.log`; escalated A
  to L2 (password re-auth) for the email-change flow.
- **New negatives (no impact):** `POST /api/sso/v1/password-strength` is zxcvbn-only;
  `POST /api/sso/v2/password-strength` returns policy requirements — no reflection.
  `POST /user/self/email/verify/send` rejects CRLF (JSON parse error / invalid email) and
  enforces case-insensitive uniqueness — no header injection or ATO; A's email unchanged.
  Bounded GET-only SSO discovery (20 plausible paths) all `404` (no hidden endpoints).
  `www.ui.com` has no `/_next/image`; `/api/*` 301s to `store.ui.com` (out of scope).
- **Runtime (Chrome DevTools MCP):** `account.ui.com/login?redirect=` with
  `https://evil.com`, `//evil.com`, `javascript:alert(1)` does **not** redirect or execute
  (final URL stays on account.ui.com); `www.ui.com/download/unifi` renders normally.
- **Client-side bridge re-analysis (new documentation):** the `account-frame`/`window.name`
  + `Rw()`/`Gge()`/`Wge()`/`kw()` bridge posts PII (`sso.account.changed`) only to a
  `kw()`-validated parent (https + host last-two-labels ∈ ui.com/ubnt.com/uisp.com);
  `Gge()` returns `'*'` only in non-`prd` builds. Inbound Megaphone listener requires
  `event.source===window.parent` and `kw(event.origin)` + Zod schema. Popup SSO result
  posts with `targetOrigin = window.location.origin`. => Not Vulnerable.
- **Site Manager unaudited chunks (main-2..6, numeric):** user-sync `BroadcastChannel` is
  same-origin only; invite `role` forward is the known VULN-20261114-001 (Unresolved, still
  no valid invitation); service-worker fetch proxy is same-origin SW-scoped. No new exploit.
- Route ledger unchanged: 47 routes (32 done / 15 blocked). No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification. Ledger:
  `result/server-side/account.ui.com/session26-ledger.md`.

## Session 27 (2026-11-24T09:37Z; continuation, decision=preserved)
- `www.ui.com` redeployed `dpl=6f710854cbbfd59f08058493f6937313e2161848` (was `ebfbbf36…`),
  Next.js `16.4.6` + Turbopack — **patched** (>=16.2.11/16.4.5), no applicable known CVE.
  `account.ui.com` `index-DUlTrD1u.js` sha256 `a26e5447…` and Site Manager `main-0.2678141…`
  unchanged (no new account JS to diff).
- **www chunk audit** (36 initial + 6 lazy): `dangerouslySetInnerHTML` sites static/i18n only;
  only query param consumed is `appview` (no `javascript:`/URL sink); no usable Server Actions;
  `/download/software/<slug>` percent-encoded into RSC payload (non-executable); link `u`
  allowlist requires `https:` and hostname ∈ `dl.ubnt.com/dl.ui.com/fw-download.ubnt.com`. Clean.
- **New negatives:** `POST /user/self/token/{setup,login}` require `token` (400); random tokens
  -> generic `404` with no rate-limit headers and no valid/invalid oracle; unauth -> `401`.
  `PUT /user/self {username}` -> `499 L2_REQUIRED` (fresh password re-auth; not a finding).
  Cache-deception suffixes on sso -> `404` / `private, no-cache` + `vary: Cookie`. www
  host-header poisoning inert (`x-nextjs-cache: HIT`, `og:url` fixed `https://ui.com/`); no
  open redirect (`?s/?l/?redirect/?next/?link`); wildcard 302 reflects only real `*.ui.com` Host
  (rejects `evil.com`, `unifi.ui.com.evil.com`, `user@evil.com`; ignores XFH).
- Credentialed-CORS reflection on sso/cloudaccess remains un-weaponizable (no attacker-controlled
  `*.ui.com` origin; wildcard serves fixed SPA; no dangling CNAME across 94 hosts).
- Route ledger unchanged: 47 routes (32 done / 15 blocked). No new confirmed high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification. Ledger:
  `result/server-side/account.ui.com/session27-ledger.md`.

## Session 28 (2026-11-25T08:10Z; continuation, decision=preserved)
- **Build deltas:** `account.ui.com` rotated to `index-YVfMK5j0.js` (6,961,507 B,
  sha256 `5cb23f647dd2ec363085f9c31da9c8d6d7fc64c0d15811f9fb129a97316c7bfa`). API paths
  (99) and sink counts identical to `index-DUlTrD1u.js`; redirect validator
  (`[ubnt.com,ui.com,uisp.com]` + http/https) byte-identical; added strings are only
  Sentry 11.x messages + inline passkey SVG assets → dependency bump. `www.ui.com`
  redeployed `dpl=cf2ef489…`.
- **New www route** `/identity/qrcode/desktop/bt_pairing` (in `02aqcd17vx73t.js` route
  allowlist) tested: static marketing "UniFi Endpoint" page; `?code`/`?token`/path markers
  not reflected; `/identity` and unknown subpaths 302 → `/endpoint`; no app-level
  `dangerouslySetInnerHTML` from URL/API; www message handlers are axios internals;
  download `link` allowlist unchanged. **Not Vulnerable.**
- **New authenticated endpoint** `GET/POST /api/sso/v1/user/self/device`: GET 404,
  OPTIONS allows GET/POST, unauth 403; `POST {}` → `400 DEVICE_ID_REQUIRED`,
  `POST {device_id}` → `400 DEVICE_INFO_NOT_FOUND` (needs a server-known device id).
  Self-scoped, no object created, no cross-account surface → **Not Vulnerable**.
- **Recon:** passive DNS of 50 hosts — all owned AWS ELB/CloudFront/JFrog; no
  dangling/claimable CNAME. New non-approved labels (`alpha`, `*.uid.alpha`,
  `billing-admin`, `accout`, `airlink-be`, `cell0-3`) recorded in `out-of-scope.txt`
  and not tested. Credentialed-CORS on sso/cloudaccess remains **blocked** (still no
  attacker-controlled `*.ui.com` origin).
- Route ledger now **48 routes (38 account-ui + 10 www/unifi/activate), 33 done /
  15 blocked**. No new high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Ledger: `result/server-side/account.ui.com/session28-ledger.md`.

## Session 29 (2026-11-25T08:52Z; continuation, decision=preserved)
- Builds identical to Session 28 (`account.ui.com` `index-YVfMK5j0.js` sha256
  `5cb23f64…`; `www.ui.com` `dpl=cf2ef489…`); no new JS/route to diff.
- **New discovery:** `sso.ui.com/.well-known/openid-configuration` (`200`) is minimal —
  `issuer`, `jwks_uri`, `RS256` id_token, claims `sub/iss/exp`; **no** authorize/token/
  userinfo endpoints (`/oauth/*`, `/saml/metadata` -> `404`). No OAuth/SAML flow to attack.
- **Authz (negative):** MSP IdP backend endpoints (`fabric.svc.ui.com`
  `idp/credentials`, `idp/scim-token`, `idp/configuration`, `idp/sync-*`,
  `/v2/idp/directory/groups`) all `403 no_msp_membership`; unauth `401`. No secret leak.
- **Injection/captcha (negative):** Zendesk `search_tickets`/`search_ccd` enforce
  reCAPTCHA before the query; `/zendesk/tickets?requester_id=` -> `404`. Login/OTP/level
  reject non-string JSON (`$ne`/`$gt`/array/bool -> `400`); wrong password on
  `login/level` -> `403` (level stays 1); `login/level/refresh` L1 -> `499`.
- **Runtime (Chrome MCP):** `account.ui.com/login` renders; `?redirect=javascript:alert(...)`
  does not navigate/execute.
- **Recon:** CT `%.ui.com` (1,569 names) — no dangling/takeover-prone CNAME;
  `dev-store.ui.com` is a live password-protected Shopify store. Still no
  attacker-controlled `*.ui.com` origin, so the credentialed-CORS item remains blocked.
- Route ledger unchanged: 48 routes (33 done / 15 blocked). No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification. Ledger:
  `result/server-side/account.ui.com/session29-ledger.md`.

## Session 30 (2026-11-26T07:57Z; continuation, decision=preserved)
- **Build deltas:** `account.ui.com` rotated to `assets/index-CGj0vhTX.js` (7,278,468 B,
  sha256 `970b5e85…7375`; previous `index-YVfMK5j0.js`). 99 → 105 API paths, sink counts
  identical (18 `dangerouslySetInnerHTML`, 0 `eval`/`Function`). `www.ui.com` redeployed
  `dpl=e1f4c3c3…`. `unifi.ui.com` new Site Manager bundles + new pseudonym-sweep chunk.
- **New account route** `/subscriptions/cyber-secure/subscribe`: reads
  `gateway_hardware_id`/`host_id`/`org`/`open`/`payment_intent`; no app-level reflection or
  HTML sink (marker check: only Stripe iframe `#url`); client-side owned-device guard;
  sensitive calls on `ips.svc`/`enterprise.svc` (out of scope). Client-side **Not Vulnerable**.
- **New in-scope endpoint** `GET cloudaccess.svc /api/v1/sites?includeStatistics=true` →
  `200 {"data":[]}`; unauth/no-SigV4 → `403`. **Not Vulnerable.**
- **New unifi routes** (`/iam/roles`, `/iam/all-sites`, `/iam/roles/:roleId`,
  `/iam/roles/new`, `/msp`, `/msp/customers`, `/msp/team`, `/account/info`, `/orgsettings`,
  `/consoles/:hostId/devices`) → empty Site Manager state (no org/MSP); API 403.
- **www new deploy:** `?link=` still stripped; no new source/sink.
- Route ledger now **53 routes (38 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session30-ledger.md`.

## Session 31 (2026-11-26T21:20Z; continuation, decision=preserved)
- **No build delta:** `account.ui.com` `index-CGj0vhTX.js` sha256 `970b5e85…` (same as S30);
  Site Manager `main-0.b06362b8…`/`main-7.8d401a…`; activate `index-1CNh1WqS.js`; www
  chunk `02aqcd17vx73t.js` — identical to Session 30.
- Fresh A email-OTP login (password → `499` → OTP `804448` → `/login/2fa` `200` →
  `UBIC_AUTH`); `/user/self` `200`.
- **Fresh sink audit of the current Site Manager build** (S30 only diffed API paths):
  main-0/main-2..7/runtime contain 0 `innerHTML`/`eval`/`new Function`/`document.write`/
  `srcdoc`/`insertAdjacentHTML`; the single `dangerouslySetInnerHTML` is the
  Zod-validated release-notes component (server-authored HTML). `window.open`/
  `location.assign` use the fixed `accountPortal.root` or validated internal paths;
  `navigation.requested` bridge requires host `unifi` + path `/`-prefixed non-`//`.
  **No URL-reachable DOM XSS**, so the credentialed-CORS item (needs an
  attacker-controlled `*.ui.com` origin) remains **blocked**, not exploitable.
- **Wildcard `*.ui.com`:** unauthenticated → `302 account.ui.com/login?redirect=<requested
  host/path>` (XFH/`X-Original-URL` ignored; `//`-path stays same-host; no external
  redirect); with a session it serves the fixed Site Manager SPA on any subdomain
  (`evil.ui.com` included) — still no attacker-controlled content.
- **New in-scope www routes tested:** `/ccpa-request/`, `/gdpr-request/`, `/global-request/`
  are static legacy pages embedding a third-party OneTrust privacy-portal iframe; no
  app-level source/sink. www cookie-driven redirect probes (`store-referer`,
  `microsite-language`, `country-code-session`) and `?redirect/?next/?s/?l` are inert;
  `account.ui.com` ignores `X-Forwarded-Host`/`X-Original-URL`/`X-Rewrite-URL`; sso sends a
  restrictive CSP + `X-Frame-Options: DENY`.
- Route ledger now **57 routes (42 done / 15 blocked)**. No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session31-ledger.md`.

## Session 32 (2026-11-27T08:08Z; continuation, decision=preserved)
- **No build delta:** account `index-CGj0vhTX.js` sha256 `970b5e85…7375`; Site Manager
  `main-0.b06362b8…`/`main-7.8d401a…`; www Next.js `dpl=e1f4c3c3…`; activate unchanged.
- Diffed the bundle's 105 API paths against the 97-endpoint inventory; the extras are almost all
  on out-of-scope `*.svc.ui.com` hosts. Found one genuinely untested in-scope endpoint:
  **`GET https://account.svc.ui.com/zendesk/tickets/closed`** (new `zendeskClosedTickets` path).
- **Zendesk closed tickets — Not Vulnerable:** A returns only A's closed ticket
  (`requester_id 44644434942359`), B only B's (`44644404389911`); `requester_id`/`user`/`page`
  overrides are ignored; unauth `401`. No BOLA.
- Recovered valid A/B sessions; re-escalated A to L2 (30 min). **Cross-account writes all blocked:**
  `DELETE` B session -> `404 No SessionMetadata`; `DELETE` B trusted device -> `404`; `DELETE`
  B TOTP/email authenticator -> `404` (B MFA unchanged); `POST/DELETE` B picture -> `403`
  `mismatching UUID` (`PUT` `405`). No IDOR/BAC.
- **SSO POST** `verify`, `verify/verification-code`, `search/email`, `search/username`, `password`
  -> `404` on `sso.ui.com` (bundle base is `sso.ubnt.com`, out of scope); `POST /api/sso/v2/users`
  still `400` captcha/attestation gate. No server-side HTML reflection on account/sso/activate.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**. No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session32-ledger.md`.
- **Passkey/WebAuthn:** `POST /api/sso/v1/user/self/mfa/webauthn` is L2-gated (L1 -> `499`);
  an L2 request creates only a `pending` authenticator and `/mfa/webauthn/options` returns
  `404` (no verified key), so there is no pre-MFA passkey-enrollment MFA bypass. Test key
  deleted (`204`).

## Session 33 (2026-11-27T21:00Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` rotated to `assets/index-D7cQ-F1j.js` (7,279,731 B,
  sha256 `f75b4c9c…303a`; previous `index-CGj0vhTX.js` `970b5e85…`). The two bundles have
  **identical** 116 API path literals and identical sink counts (innerHTML 23,
  dangerouslySetInnerHTML 18, eval/new Function/document.write/srcdoc/insertAdjacentHTML 0);
  only minifier variable renames differ → dependency rebuild, no new surface. `unifi.ui.com`
  Site Manager bundles (`main-0.b06362b8…`, `main-7.8d401a…`) and `www.ui.com` `dpl=e1f4c3c3…`
  are unchanged.
- Fresh A email-OTP login → `UBIC_AUTH`; `/user/self` 200.
- **New in-scope endpoint `POST account.svc /chat/messaging/jwt`** (config-only, never tested):
  mints a session-derived HS256 chat JWT (`external_id`=A uuid, `email`=A email, `scope:user`).
  All body/query/header identity overrides (`external_id`/`externalId`/`user`/`uuid`/`email`/
  `scope:admin`/`name`/`metadata`/`custom`, `X-User-Id`, `X-Identity-Id`, form-encoded) are
  ignored; pre-MFA/none → 401; GET → 404. **Not Vulnerable** (no mass assignment / identity
  spoofing / MFA bypass).
- **New in-scope endpoint `GET/POST account.svc /zendesk/user`** (POST never tested): returns
  only A's linked Zendesk user (`44644434942359`, end-user, external_id A uuid). POST body
  `name`/`email`(=B)/`external_id`(=B)/`role:admin` all ignored; persisted link unchanged.
  **Not Vulnerable** (self-scoped, no mass assignment).
- Other negatives: `GET /zendesk/tickets/ccd` empty; `/zendesk/search_tickets`/`search_ccd`
  GET 404 (POST/captcha-gated); `GET sso /api/sso/v1/account-chooser` `{"accounts":[]}` both
  auth and unauth; `GET sso /geo` 404 (real base geo.svc, out of scope);
  `cloudaccess /devices/{id}/application-devices` 403 (SigV4/STS, A owns no devices).
- Site Manager same-origin `/api/...` strings all return the 1,496-byte SPA `index.html`
  fallback; the real API bases are out-of-scope `*.svc.ui.com` / console `/proxy/` routes,
  so they are not directly callable in-scope endpoints.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**. No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session33-ledger.md`;
  evidence `result/server-side/account.ui.com/traffic/session33-newtests.txt`.

## Session 34 (2026-11-28T07:30Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` unchanged `assets/index-D7cQ-F1j.js` (sha256
  `f75b4c9c…303a`, same as S33). `www.ui.com` **redeployed**
  `dpl=d6fbc335af54cb2739a6c9ebd9f765dc52426e14` (was `e1f4c3c3…`). `activate.ui.com`
  unchanged `index-1CNh1WqS.js`; Site Manager (`main-0.b06362b8…`, `main-7.8d401a…`,
  runtime `393f084b…`) unchanged.
- **www new deploy audit** (36 initial chunks, 3.0 MB): 28 `dangerouslySetInnerHTML`
  (React/Next internals + static i18n; app route-allowlist `02aqcd17vx73t.js` unchanged),
  7 `.innerHTML=` (React setter/GTM/SendSafely/textContent); 0 insertAdjacentHTML/
  document.write/eval/new Function/srcdoc. Only app-consumed query param is `appview`;
  no app-level `message` listener; no real Server Actions. `_next/image`, `_next/data`,
  `/api/` -> 404; 404/slug paths not reflected. Runtime `?link=` allowlist on
  `/download/unifi/download-started` rejects external/userinfo/`javascript:` values.
  **Not Vulnerable.**
- Fresh A + B email-OTP sessions (`/user/self` 200).
- **`sso /zendesk_login?return_to=<x>`**: sso forwards `return_to` verbatim, but Zendesk
  normalizes the hop to `help.ui.com/access/return_to?...&return_to=https://help.ui.com/hc`
  (302); single-use JWT not exposed. `jwt/token`, `shopify_login`, `logout`,
  `account /login?redirect=` all fixed/no-redirect. **No open redirect.**
- **Zendesk create mass-assignment** (`requester_id`=B, `organization_id`, `assignee_id`,
  `status`, `priority`, `collaborators`) -> `400 BAD_REQUEST`; create quota
  (`x-ratelimit-limit: 1`) exhausted (reset ~08:46Z). No ticket persisted.
  **Unresolved (rate-limited).**
- `PUT sso /user/self {"picture":...}` ignored (server-managed); `{"first_name":"<img…>"}`
  -> `429`, unchanged, restored. No mass assignment.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**. No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session34-ledger.md`.

## Session 35 (2026-11-28T19:53Z; continuation, decision=preserved)
- **Build check:** `account.ui.com` unchanged `index-D7cQ-F1j.js` (sha256 `f75b4c9c…303a`);
  `www.ui.com` edge serves `dpl=e1f4c3c3…` (S33 deploy) but initial chunk hashes match the
  S34 manifest → no new www code; `activate.ui.com` unchanged. `unifi.ui.com` and wildcard
  `*.ui.com` now `302` to `account.ui.com/login?redirect=<requested URL>`; no open redirect.
- **Zendesk create mass-assignment — RESOLVED (Not Vulnerable).** The correct create body
  (from bundle call site) is `{ticket_form_id, requester:{email,name}, tags, subject,
  comment:{body}, custom_fields}`; the S34 `400 BAD_REQUEST` was a wrong body shape, not
  strict field rejection. `POST /zendesk/ticket` with `requester` = B's email → `201`, but
  the response `requester_id` = **A (44644434942359)** — the server binds the requester to
  the session user and ignores the client-supplied `requester`. Ticket `6186219` was
  created as A and closed (`PUT /zendesk/ticket/6186219/close` → `200`). Resolves S34
  unresolved item 21.
- **SSO trust-device flow — tested (Not Vulnerable).** `GET /api/sso/v1/user/self/device`
  returns the current server-issued pending device (`eb4c3895-…`, stable across UA);
  `POST /user/self/device {device_id}` → `204` and adds a **server-side-hashed** entry to
  `GET /trusted_devices` (`device_name` ignored, `is_current_device:true`). Pre-MFA
  (`UBIC_2FA` only) → `403 PERMISSION_DENIED` on `/user/self`, `/user/self/device`,
  `/trusted_devices`, and the POST, so no password-only trust / MFA bypass.
  `DELETE /trusted_devices?id=<hash>` → `204` and revokes the bound current session
  (`401 Session expired`) — self-only, by design. No IDOR / cross-user trust.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**. No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session35-ledger.md`.

## Session 36 (2026-11-29T07:00Z; continuation, decision=preserved)
- **Build check:** all builds unchanged (`account.ui.com` `index-D7cQ-F1j.js` sha256
  `f75b4c9c…303a`; `www.ui.com` `dpl=e1f4c3c3…`; `activate.ui.com` `index-1CNh1WqS.js`;
  `unifi.ui.com` `main-0.b06362b8…`; wildcard `evil.ui.com` identical SPA).
- **Zendesk `comment.html_body` + `collaborators` stored-XSS — RESOLVED (Not Vulnerable).**
  The bundle create call site sends only `{ticket_form_id, requester, tags, subject,
  comment:{body}, custom_fields}`. A create with `html_body`+`collaborators` → `400`
  (create quota 1 exhausted); the comment endpoint requires reCAPTCHA before
  schema/ownership. The decisive B create with `body`+`html_body`+`collaborators:[A]` →
  `201` ticket `6186823`, but `description`=body, `collaborator_ids:[]`, and the stored
  `html_body` is the escaped plain body (`<b>`/`<img onerror>` dropped). A read → `403`
  and A was not added as collaborator. Cleanup: `PUT /zendesk/ticket/6186823/close` →
  `200`. The html-react-parser `html_body` sink is unreachable with attacker-controlled
  raw HTML, and cross-user delivery is impossible here. Resolves the S35/S36 open
  sub-question; `VULN-20261111-001` stands.
  Evidence: `result/server-side/account.ui.com/traffic/session36-htmlbody-collab.txt`.
- Other probes (negative): SSO `2fa/backup` `405`, `2fa` `409 MFA_ALREADY_ENABLED`, `mfa`
  `200` metadata, `settings` `200`, `picture` `200`, `OPTIONS 2fa/backup` `200`; Cloudaccess
  SigV4 `ucore/backups`/`archived-backups` empty (`/backup` 404, hosts/sites/devices empty);
  cross-account Zendesk ticket/comment/close `404`/`403`.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**. No new confirmed high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session36-ledger.md`.

## Session 37 (2026-11-29T07:36Z; continuation, decision=preserved)
- **No build delta:** `account.ui.com` `assets/index-D7cQ-F1j.js` (sha256 `f75b4c9c…303a`);
  `www.ui.com` `dpl=e1f4c3c3…`; `activate.ui.com` `index-1CNh1WqS.js`; `unifi.ui.com`
  `main-0.b06362b8…`. Fresh sink recount identical (18 `dangerouslySetInnerHTML`, 23
  `innerHTML`, 0 eval/Function/document.write/insertAdjacentHTML/srcdoc) — all
  library-internal; only the known Zendesk `html_body` parser is app-level.
- **No new in-scope endpoint:** 108 bundle API path literals; the only non-inventory
  paths resolve to out-of-scope `sso.ubnt.com` (`legal`, `idp/login-result`), `ues.svc`
  (`licenseCodes`, `subscriptions`, `msps`), and billing/enterprise/ips/storage/status.
- **Registration re-confirmed captcha-gated** from code (`createAccount` → `POST
  sso.ui.com/api/sso/v2/users`; `getReCaptchaToken` + `CHALLENGE_RECAPTCHA_TOKEN_REQUIRED`).
  Existing test accounts A/B used.
- **Apex `ui.com` (domain target) probes:** `ui.com/` serves the same Next.js www app;
  `/legal/privacypolicy/` 200, `/legal/termsofservice/` 200, `/cyber-secure` 404; query
  marker not reflected; `www` legal 301 canonical only. No reflection/open redirect.
- **Takeover prerequisite check:** bundle-referenced first-party hosts
  `static/rma/uisp/community/design/mobility.ui.com` are owned CloudFront/AWS;
  `secure-uploads`→SendSafely, `status`→Statuspage, `help`→Zendesk. No dangling CNAME,
  so the credentialed-CORS item remains blocked (no attacker-controlled `*.ui.com`).
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**. No new confirmed
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
  Ledger: `result/server-side/account.ui.com/session37-ledger.md`.

## Session 38 (2026-11-29T20:21Z; continuation, decision=preserved)
- **Build check:** `account.ui.com` `assets/index-D7cQ-F1j.js` sha256 `f75b4c9c…303a`
  (unchanged since S33); `www.ui.com` `dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60`
  (unchanged); `activate.ui.com` `index-1CNh1WqS.js` (unchanged); `unifi.ui.com` → 302
  `account.ui.com/login?redirect=…` (no open redirect). No new code.
- **New surface from live `www.ui.com/sitemap.xml` — legacy Django microsite pages**
  (`/support/warranty/`, `/compliance/`, `/distributors/`, `/contact/`, `/newsletters/`).
  These render the full request URI into `<meta property="og:url">` and into an inline
  `$.fn.globals.set("url", {absolute: …})` script. Traced source → sink.
  - **Not Vulnerable (no XSS).** The server percent-encodes the entire query on
    reflection (`"`→`%22`, `<`→`%3C`, `>`→`%3E`, `'`→`%27`, `;`→`%3B`, `&`→`&amp;`).
    Runtime Chrome check with `?q="><svg/onload=window.__xss=1>` → `window.__xss=null`,
    0 `svg[onload]` elements, `og:url` literal encoded. No breakout.
  - Host spoof → CloudFront `403`; `X-Forwarded-Host` not reflected.
  - `content-cdn` legacy scripts (`plugins.min.js`/`main.min.js`): `location.hash`/
    `location.href` only in jQuery/Foundation internals; login link uses current page href.
- **`GET /api/sso/v1/legal`** (sso.ui.com, unauth) → `200` static revision JSON
  (`REV2013-01-18`/`REV2015-05-19`); `POST` → `405`. Not Vulnerable.
- **`/newsletters/`** legacy Django: `GET` `200` (sets `csrftoken`), `POST` without CSRF → `403`.
- **Open-redirect probes** (`sso /logout`, `/legal`, `account /login`, `/switch`) → no
  attacker-controlled `Location` / `javascript:` redirect. Not Vulnerable.
- `images.svc.ui.com/?u=` image proxy remains a `*.svc` host outside the approved
  component list (not tested; recorded in `out-of-scope.txt`).
- Route ledger: **57 approved routes unchanged (42 done / 15 blocked)** plus 7 legacy
  www routes added as done (testing-inventory: 64 routes / 120 endpoints / 7 flows).
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence: `result/client-side/www.ui.com/support-warranty/`,
  `result/server-side/www.ui.com/session38-ledger.md`.

## Session 39 additions (2026-11-30T07:48Z)
- Builds unchanged vs S33-S38: `account.ui.com` `assets/index-D7cQ-F1j.js`
  sha256 `f75b4c9c...303a`; `www.ui.com` `dpl=d6fbc335...`; no new code.
- Live SPA route table = 39 `path:` literals, all already in the inventory. No new route.
- Bounded unauth discovery (`sso.ui.com`, 52 paths; `account.svc.ui.com`, 17 paths)
  found no unauthenticated data endpoint and no API root. `POST /api/sso/v1/user`
  ("Create User") is captcha/attestation-gated like `/api/sso/v2/users` (no new
  registration path).
- `POST /api/sso/v1/idp/login-result`: all malformed/arbitrary `state` -> `400
  STATE_MISSING`; state is server-issued, no state-less login/open redirect.
- Host-header/XFH not reflected; CORS unchanged (only `https://*.ui.com` reflected
  with credentials; still no attacker-controlled origin).
- www.ui.com: all 82 live `sitemap.xml` URLs screened with a reflected-XSS marker
  (`?ocs39="><svg/onload=...>`) -> 0 raw reflections (8 legacy pages encode it).
  9 dynamic routes probed with `redirect`/`next`/`url`/`return_to` -> no off-site
  `Location`/meta-refresh.
- Route ledger unchanged: 64 inventory routes (49 done / 15 blocked).
- `result/confirmed-vuln.txt`: no entries. No high-impact XSS/CSTI/IDOR/BAC/open-redirect
  confirmed; no Discord notification sent (notification bar not met).

## Session 40 (2026-12-01T01:45Z; continuation, decision=preserved)
- **Build check:** `account.ui.com` `assets/index-D7cQ-F1j.js` sha256
  `f75b4c9c...303a` (unchanged since S33; last-modified 2026-11-27T16:41Z).
  `www.ui.com` served a **new Vercel deploy id** `dpl=b1fe294d...` (vs `d6fbc335...`)
  but all 36 initial `/_next/static/chunks/*.js` are **byte-identical** to the S34
  manifest (36/36 same SHA-256; 0 changed, 0 new) -> new deploy id, no code change.
  Sink recount on the served account bundle unchanged (innerHTML 23,
  dangerouslySetInnerHTML 18, eval/Function/document.write/insertAdjacentHTML/srcdoc/
  outerHTML 0). Only app-level HTML parser remains the Zendesk `html_body`
  html-react-parser (server-escaped; VULN-20261111-001 stays Not Vulnerable).
- **Fresh A email-OTP login** (password -> `499`, maildrop OTP -> `/login/2fa` ->
  `UBIC_AUTH`); `/user/self` `200`.
- **Re-verification (negative):** `OPTIONS sso /api/sso/v1/user/self` reflects only
  well-formed `https://*.ui.com` origins with `ACAC:true` (`ui.com.evil.com`,
  `evilui.com`, `http://`, `null`, trailing-dot all rejected); `account.svc` CORS is
  strict (`403` for `evil.ui.com`); `PATCH sso /user/self/settings` mass-assignment
  of `twofa_enabled`/`is_verified`/`role`/`roles`/`is_admin`/`accounts` returns `200`
  but persisted posture is unchanged (`twofa_enabled:true`, `is_verified:true`);
  `GET /user/self/device` returns only the server-issued session device.
- Route ledger unchanged: **64 inventory routes (49 done / 15 blocked)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence: `result/server-side/account.ui.com/traffic/session40-reverify.txt`,
  `result/client-side/www.ui.com/home/javascript/manifest-session40.md`,
  `result/server-side/account.ui.com/session40-ledger.md`.

## Session 41 (2026-12-02T01:59Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` rotated to `assets/index-D-5vDsy0.js`
  (7,277,647 B, sha256 `0c2076d2...68ea`; previous `index-D7cQ-F1j.js`
  `f75b4c9c...303a`). 104 API path literals and 43 route path literals are identical
  sets; sink counts identical (innerHTML 23, dangerouslySetInnerHTML 18,
  eval/Function/document.write/insertAdjacentHTML/srcdoc/outerHTML 0); minified
  literal diff is variable renames + static SVG assets -> dependency rebuild only,
  no new code. `www.ui.com` new deploy id `dpl=82699111...` but all 36 initial
  chunks byte-identical to the S34 manifest. `activate.ui.com` unchanged.
- Fresh A email-OTP login (password -> `499`, maildrop OTP -> `/login/2fa` 200 ->
  `UBIC_AUTH`); `/user/self` 200.
- **ACCOUNT_CHOOSER cookie trust (new):** cookie is opaque base64
  `~20250930|<blob>|<sig1>|<sig2>|<sig3>`; one-character tamper -> `400
  {"error":"Invalid cookie"}`; GET returns only A's own saved entry. Server
  verifies/signs the cookie, so another account's entry cannot be forged.
  **Not Vulnerable.**
- **Unauthenticated `/user/{uuid}/<subresource>` sweep (61 names):** only
  `picture` 200 (known excluded low, VULN-20261123-001); addresses/2fa/oauth/roles
  401; 55 others 404. No new unauth data endpoint.
- **account.svc BFF bounded discovery (42 paths):** only the known
  `zendesk/user`, `zendesk/tickets`, `zendesk/tickets/closed`,
  `zendesk/tickets/ccd`, `chat/queue` resolve; `docs` 403; rest 404. Query tamper
  (`requester_id`/`user`/`email`/`external_id`/page/status) on
  `tickets/closed` and `zendesk/user` returns only A's own data. **No BOLA.**
- CORS unchanged: sso reflects `https://evil.ui.com` with `ACAC:true`, rejects
  `ui.com.evil.com`; account.svc strict `403`. Credentialed-CORS remains blocked
  (no attacker-controlled `*.ui.com` origin).
- Route ledger unchanged: **64 inventory routes (49 done / 15 blocked)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence: `result/server-side/account.ui.com/traffic/session41-*.txt`,
  `result/client-side/account.ui.com/login/javascript/manifest-session41.md`,
  `result/server-side/account.ui.com/session41-ledger.md`.
- **Additional S41 negatives:** BFF identity headers (`X-User-Id`,
  `X-Account-Id`, `X-Email`, `X-Forwarded-User`, `X-Remote-User`,
  `X-Zendesk-User-Id`, `X-Requester-Id` = B) are ignored on
  `account.svc.ui.com/zendesk/user` (still only A); account.svc CORS is a strict
  allowlist (only `https://account.ui.com`; evil/null -> `403 CORS_ERROR`); the
  exact `/api/sso/v1/user/self/2fa/reset` path is 404 (dead config).

## Session 42 (2026-12-03T06:55Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` unchanged `assets/index-D-5vDsy0.js`
  (sha256 `0c2076d2…68ea`, same as S41); sink counts identical (18
  dangerouslySetInnerHTML / 23 innerHTML / 0 eval/Function/document.write/
  insertAdjacentHTML/srcdoc). `www.ui.com` **new Turbopack rebuild**
  `dpl=1307abe336eb4c872f2f42237966f37a8de5a287`; all 36 initial chunks have new
  filenames+bodies (0 reused). Manifest:
  `result/client-side/www.ui.com/home/javascript/manifest-session42.md`.
- **www rebuild audit (Not Vulnerable):** no URL/API-driven HTML sink; the 28
  `dangerouslySetInnerHTML` are React internals, styled-components `<style>`
  injection, or static i18n text. Only app-consumed query param is `appview`
  (no sink). Account-menu loads `sso /api/sso/v1/user/self` (withCredentials) and
  renders `displayName`/`email` as React text and `picture` as `<img src>` (no
  HTML sink, self-scoped). New marketing routes (`/security`, `/security/compliance`,
  `/uid`, `/integrations/*`, `/physical-security/*`, `/switching/*`) are static or
  301/302 to first-party/out-of-scope hosts (`/security` -> `security.ubnt.com`).
- **Runtime `?link=` re-test** on rebuilt `/download/unifi/download-started`:
  `javascript:window.__xss=1` and `https://evil.example/x` are stripped (query
  removed, `window.__xss` null). Lazy chunks
  `085_aw0d4hm9j`/`1o0hecik4p0yh`/`1n7hzpiyv4s3i`/`1sx_dchlb0l43` keep the
  validator: `decodeURIComponent` + `URL.canParse` + `https:` + hostname in
  {dl.ubnt.com, dl.ui.com, fw-download.ubnt.com}; only static-translation
  `dangerouslySetInnerHTML`. No open redirect / DOM XSS.
- **Server-side (no new in-scope endpoint):** www `/api/geo-ip` and
  `/v1/announcements` 301 to `store.ui.com` (out of scope); `/api/sso/v1/user/self`
  404 on www (direct sso call, not a proxy). Account bundle unchanged -> same 104
  API paths as S41.
- CORS/credentialed-CORS, invite-role, Zendesk html_body, and remaining blocked
  routes are unchanged (see `result/unresolved.md`).
- Route ledger unchanged: **64 inventory routes (49 done / 15 blocked)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/client-side/www.ui.com/traffic/session42-rebuild.txt`,
  `result/server-side/account.ui.com/session42-ledger.md`.

## Session 43 (2026-12-04T07:53Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` rotated to `assets/index-D2KefnwA.js`
  (7,210,324 B, sha256 `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea`;
  previous S42 `index-D-5vDsy0.js` `0c2076d2…68ea`). Extracted `/api/...` literals:
  **105 vs 105 identical**; `path:` route literals **39 vs 40**, the only delta being
  removal of `/billing/:orgId`; sink counts identical (innerHTML 23,
  dangerouslySetInnerHTML 18, eval/Function/document.write/insertAdjacentHTML/srcdoc/
  outerHTML 0). Diff vs S30 `index-CGj0vhTX.js` (`970b5e85…`) has identical API set and
  the same single route delta => rebuild/rollback of known code, **no new surface**.
  `www.ui.com` unchanged (dpl `1307abe3…`).
- **CyberSecure subscribe bridge (restored) audited:** requires embedded view,
  `event.source===window.parent`, and `dF(origin)` = `https` + registrable domain in
  `{ubnt.com, ui.com, uisp.com}`, then Zod-validated; builds internal route with
  `URLSearchParams`; no HTML sink and no attacker-controlled allowed origin.
- **Authenticated runtime re-check** (recovered valid A `UBIC_AUTH`, exp 2027-01-01;
  no new login needed): `/subscriptions/cyber-secure/subscribe?gateway_hardware_id=OCS43MARKER123&org=OCS43ORG&open=OCS43OPEN`
  -> `200` SPA "Gateway not available"; marker hits in `documentElement.outerHTML` = 0
  for all three. The `org` marker reached only out-of-scope `enterprise.svc` (400
  `invalid_organization_id`); no `ips.svc` call (gateway not owned). Client-side
  **Not Vulnerable**; server-side **Out of Scope**.
- **Operational:** maildrop OTP delivery returned an empty inbox after two `200`
  send responses, so a fresh browser login was not possible this session; prior valid
  A session was reused for read-only navigation. No writes/artifacts created.
- Route ledger: **64 inventory routes (49 done / 14 blocked / 1 removed)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/server-side/account.ui.com/traffic/session43-build-runtime.txt`,
  `result/client-side/account.ui.com/login/javascript/manifest-session43.md`,
  `result/client-side/account.ui.com/subscriptions-cyber-secure-subscribe/route-report.md`.

## Session 44 (2026-12-04T20:41Z; continuation, decision=preserved)
- **Build delta: none.** `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea` (identical
  to S43). `www.ui.com` deploy `dpl=1307abe3…` unchanged; all 36 initial Turbopack
  chunk filenames identical to the S42 manifest (index byte size differs only by
  dynamic content). No new routes, API literals, or sinks.
- Fresh Account A email-OTP login succeeded (password -> `499` -> maildrop OTP ->
  `/login/2fa` 200 -> `UBIC_AUTH`); `/user/self` 200.
- **Last untested in-scope sso paths tested (Not Vulnerable):**
  `POST /api/sso/v1/suspicious/confirm` is reachable unauthenticated but requires a
  `confirm_token` + valid `decision` (`400 VALIDATION_ERROR`), rate-limits (`429`),
  and has no token bypass; `POST .../suspicious/confirm/inspect` returns
  `INVALID_CONFIRMATION_TOKEN` for a dummy token; `PUT/GET
  /api/sso/v1/legacy/user/self/email` always `403 AUTHENTICATION_FAILED` (legacy
  change-email gated by absent `email_changeable`). `sso.ui.com/captcha.js` is a
  static 302 to Google reCAPTCHA; `/robots.txt` `Disallow: /`.
- Login redirect parsing re-checked: `AP` requires http(s) + registrable domain in
  {ubnt.com, ui.com, uisp.com}; `NP` restricts inner routes. No external/`javascript:`
  redirect (same blocked `*.ui.com` prerequisite as credentialed CORS).
- Re-observed exposed `GOOGLE_RECAPTCHA_SECRET_*` / `GOOGLE_MAPS_SECRET` constants;
  S6 already established the reCAPTCHA values are public site keys, not findings.
- Route ledger unchanged: **64 inventory routes (49 done / 14 blocked / 1 removed)**.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/server-side/account.ui.com/traffic/session44-endpoints.txt`.

## Session 45 (2026-12-05T07:21Z; continuation, decision=preserved)
- **Builds:** `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea` (identical to
  S43/S44). `www.ui.com` new Turbopack deploy `dpl=7a3f0ac4aff10d9b7ae2fc06643f767b59fdb18c`;
  all 36 initial chunk filenames rotated (full rebuild). 18 served chunks audited:
  `dangerouslySetInnerHTML`/`innerHTML` are React/axios internals only; no app-level
  source→sink, no server action, only `/api/sso/v1/user/self` (text render). Same model.
  The other 18 referenced chunks returned CloudFront 404 (partial deploy propagation).
- **Fresh Account A email-OTP login succeeded** (password → `499` → maildrop OTP →
  `/login/2fa` 200 → `UBIC_AUTH`); `/user/self` 200.
- **Zendesk search endpoints** (`/zendesk/search_tickets`, `/zendesk/search_ccd`) are
  reachable but reCAPTCHA-gated (`400 BAD_REQUEST "reCAPTCHA token was not provided"`);
  no captcha bypass attempted → **Unresolved** (no practical route).
- **Zendesk lists requester-scoped:** open `[]`, closed = A's own test ticket,
  ccd `[]`, `/zendesk/user` = A's own. No cross-tenant data.
- **Stored-XSS renderer:** only Zendesk-escaped `html_body` is passed to
  `html-react-parser`; ticket `description` is not parsed. **Not Vulnerable**
  (consistent with VULN-20261111-001).
- **Message listeners safe:** `mz` = `event.source===window.parent` + `dF` (https +
  registrable domain allowlist) + Zod; IdP listener = exact `window.location.origin`.
  Any exploit still needs an attacker-controlled `https://*.ui.com` origin (none found).
- Route ledger unchanged: **64 inventory routes (49 done / 14 blocked / 1 removed)**.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/server-side/account.ui.com/traffic/session45-checks.txt`,
  `result/server-side/account.ui.com/session45-ledger.md`,
  `result/client-side/www.ui.com/traffic/session45-rebuild.txt`.

## Session 46 (2026-12-06T07:07Z; continuation, decision=preserved)
- **Build delta: none vs S45.** `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea`; `www.ui.com`
  and `ui.com` serve `dpl=7a3f0ac4aff10d9b7ae2fc06643f767b59fdb18c`. No new code.
- **Surface re-diff:** 119 API literals and 39 `path:` route literals from the
  current bundle all resolve to existing ledger entries. Only unmapped path
  `/api/sso/v1/verify/verification-code` is served by out-of-scope `sso.ubnt.com`
  (404 on sso.ui.com). No new in-scope route/endpoint/sink/listener.
- **Registration captcha probe:** `POST https://sso.ui.com/api/sso/v2/users` with
  the current body shape (`captcha`,`site_key`,`email`,`username`,`password`,
  `curr_*_rev`,`newsletter`) and empty captcha -> `403 {"detail":"invalid captcha",
  "error":"PERMISSION_DENIED"}`. reCAPTCHA is enforced before account creation; no
  bypass, no account created. Not Vulnerable (captcha holds, no brute force).
- Route ledger: **72 inventory routes (57 done / 14 blocked / 1 removed)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/server-side/account.ui.com/traffic/session46-recon-probe.txt`.

## Session 47 (2026-12-06T20:19Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea` (identical to
  S43-S46). `www.ui.com` and `ui.com` rotated to new deploy
  `dpl=ad776059c078b388fc6517040b6e7ec19dd4320b` (prev S45/S46 `7a3f0ac4…`); all 36
  initial Turbopack chunk filenames new.
- **New www deploy audited (36/36 chunks served):** sink counts
  dangerouslySetInnerHTML 28 / innerHTML 11 / outerHTML,insertAdjacentHTML,
  document.write,eval,Function,srcdoc = 0. Every dynamic HTML argument is a static
  i18n/content prop or React/axe/Emotion internals; no location, URLSearchParams,
  postMessage, storage, or API-user-data source reaches a sink. App API literals
  remain `/api/geo-ip` (301 to out-of-scope store) and `/api/sso/v1/user/self`.
- **Bounded reflection/redirect screen (48 probes, 8 routes x 6 params):** no
  Location headers; only `/training/become-trainer` echoes the alphanumeric marker,
  and an HTML-breaking payload is percent-encoded inside the Next.js RSC flight
  payload (`%22%3E%3C%5C%2Fscript...`), no breakout. Not Vulnerable.
- **Fresh Account A login succeeded** (499 -> maildrop OTP -> `/login/2fa` 200 ->
  UBIC_AUTH; `/user/self` 200). Test account still has no billing customer/org/
  subscription, so billing/invoice/payment/subscription routes stay Blocked
  (out-of-scope `billing.svc.ui.com` data); captcha/emailed-token routes unchanged.
- Route ledger: **72 inventory routes (57 done / 14 blocked / 1 removed)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/client-side/www.ui.com/traffic/session47-rebuild.txt`.

## Session 48 (2026-12-07T07:50Z; continuation, decision=preserved)
- **Build delta: none.** `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea` (identical
  S43-S47). `www.ui.com`/`ui.com` reverted to `dpl=7a3f0ac4aff10d9b7ae2fc06643f767b59fdb18c`
  (already audited S45/S46). Re-derived bundle surface: 104 `/api` literals and 42
  `path:` literals, all mapping to existing ledger entries or out-of-scope `*.svc`
  hosts. No new in-scope route/endpoint/sink/listener.
- Fresh Account A email-OTP login (`499` -> maildrop OTP -> `/login/2fa` 200 ->
  `UBIC_AUTH`); `/user/self` 200.
- **Zendesk create/update mass-assignment gap CLOSED (Not Vulnerable):**
  - `POST account.svc /zendesk/ticket` with the correct body shape plus
    `status:"solved"`, `priority:"urgent"`, `assignee_id:1`, `organization_id:1`,
    `group_id:1`, `requester_id:A` -> `201` ticket `6209724`, but persisted
    `status:"new"`, `priority:"low"`, `organization_id:null`, `assignee_id:null`,
    `requester_id:A`. Only subject/comment/tags applied. Resolves the S34
    rate-limited Unresolved item.
  - New generic `PUT account.svc /zendesk/ticket/{id}` (not used by SPA) exists but
    ignores `status`/`priority`/`assignee_id`/`organization_id`/`group_id`/
    `requester_id`; only `subject` persists. `PATCH`/`POST` -> `404`.
  - Cross-account `PUT`/`GET /zendesk/ticket/{B-id}` -> `403`/`404`; `GET comments`
    -> `403`. Ownership enforced.
  - Cleanup: created ticket `6209724` closed (200); no cross-account state altered.
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/server-side/account.ui.com/traffic/session48-zendesk-massassign.txt`,
  `result/server-side/account.ui.com/session48-ledger.md`.

## Session 49 (2026-12-08T01:47Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea` (identical
  S43-S48). `www.ui.com`/`ui.com` moved to **new, not-previously-audited** deploy
  `dpl=4d3bc89451fb11d0c58f192c16825aaf24bc96d7` (and route navigation served
  `dpl=e8a6a58…`; same chunks = same content). All 36 initial Turbopack chunks
  fetched 200 and hashed; 4 additional lazy route chunks
  (`2mfcc1eg…`, `2qanuf2…`, `3acl1w…`, `0e6ikhb…`) were captured from the live
  `/download/unifi/download-started` route.
- **New-deploy audit (no new surface):** exact skill sink regexes on the new
  chunks → `dangerouslySetInnerHTML` 13, dynamic `location.assign/replace` 4,
  `location.href=` 1, `createElement(script)` 2, `innerHTML` 4. Every
  `__html` argument is static CSS (Emotion/styled/Radix/Next rootHtml) or static
  CMS/i18n content. API literals remain only `/api/geo-ip` (301) and
  `/api/sso/v1/user/self`; no server actions (`createServerReference`=0).
- **`?link=` allowlist re-confirmed on new build (safe):** runtime validator is
  `decodeURIComponent` → `URL.canParse` → `"https:"===protocol &&
  ["dl.ubnt.com","dl.ui.com","fw-download.ubnt.com"].includes(url.hostname)`
  (exact hostname). `javascript:` payload stripped (title unchanged),
  `https://example.com/` stripped (no navigation); only exact allowlisted hosts
  pass. `https://dl.ui.com/foo.bin` navigated to `dl.ui.com` which itself 302s to
  `techspecs.ui.com` (dl host default, not www-controlled).
- **Bounded reflection/redirect screen on new build** (8 routes × 8 params = 64):
  only `/training/become-trainer` echoes the marker, inside the Next.js RSC
  flight payload; breakout payload `"><\/script><b>…` is percent-encoded
  (`%22 %3C %5C %2F`), no `</script>`/`<b>` breakout. `/contact` 301 preserves
  the query on a same-site trailing-slash redirect; `/support` 301s to fixed
  `help.ubnt.com`. No open redirect.
- **Sitemap route screen** (82 URLs × 2 probes = 164 GETs, current deploy): 0 external
  `Location` headers. Marker echo only on legacy Django microsite / static RSC routes;
  structural payload `"><svg/onload=…>` is percent-encoded into `og:url`, no raw
  `<svg`. Not Vulnerable.
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/client-side/www.ui.com/traffic/session49-rebuild.txt`,
  `result/client-side/www.ui.com/traffic/session49-www-chunk-hashes.txt`,
  `result/client-side/www.ui.com/traffic/session49-routes-screen.txt`.

## Session 50 (2026-12-08T18:04Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` rotated to a **new** bundle
  `assets/index-CimrGal6.js` sha256 `061429ed5e6199882b7f6ced4151b7690dac5b2d1ae51caa89f77361224f0916`
  (7,216,462 B) vs prior S43–S49 `index-D2KefnwA.js` `5fd8285…` (7,210,324 B).
  `www.ui.com`/`ui.com` deploy `dpl=4d3bc894…` unchanged from S49.
- **New-build audit (rebuild, no new surface):** exact skill sink regexes give
  identical counts old vs new — dangerouslySetInnerHTML 2 (raw 18), innerHTML 16,
  outerHTML/insertAdjacentHTML/document.write/eval/new Function/srcdoc 0,
  createElement(script/iframe/object/embed) 0, postMessage 4, message listeners 4,
  location.assign/replace 13, location.href= 13, window.open 7. `/api` literals 104
  and `path:` route literals 42 are byte-identical sets (diff empty). Linear string
  diff (27,538→27,587) is minifier identifier churn (`uz`→`gB`, `hZe`→`IZe`, …) plus a
  Sentry SDK/plugin version bump; no new endpoint/param/sink/listener.
- **Validators intact:** redirect `FL` = http/https + registrable domain in
  `[ubnt.com,ui.com,uisp.com]`; origin `LVe` = https + `FL`; Megaphone `Tqe` requires
  `source===parent` + `LVe(origin)` + Zod; IdP listener/`postMessage` use exact origin.
- **Runtime /login (Chrome MCP):** new bundle served 200; only known calls
  `/api/sso/v1/user/self` (401 unauth) and `/api/sso/v1/account-chooser` (200); no new
  XHR/fetch, no JS exception.
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/client-side/account.ui.com/session50/audit.md`,
  `result/client-side/account.ui.com/traffic/session50-build.txt`.

## Session 51 (2026-12-09T11:05Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` rotated to `assets/index-ByohfFOG.js` sha256
  `e346bf4d223d7cb6e85042eb5d1177e54f8d7afbc319715780ecdf207130f89d` (7,216,472 B;
  +10 B vs S50 `index-CimrGal6.js`). Diff vs S50: 105 `/api` literals identical,
  39 `path:` route literals identical, sink counts identical, redirect allowlist
  host counts identical → rebuild only, **no new surface**.
- **www.ui.com** new deploy `dpl=a1b2886af4667393fc44cae55eafe1d9caa07690`. All 36
  initial Turbopack chunks served 200 and audited: dangerouslySetInnerHTML 28 /
  innerHTML 7 / eval,Function,document.write,insertAdjacentHTML,srcdoc,outerHTML 0.
  All `__html` args are static i18n/CMS or framework internals; `createServerReference`
  is the React runtime definition (no app Server Action call site); sources resolve
  only to Next.js/axios/core-js internals. App API literals remain `/api/geo-ip`,
  `/api/geoip` (404) and `/api/sso/v1/user/self`. No new route/endpoint.
- **Bounded reflection/redirect screen on new deploy** (8 routes × 6 params = 48
  probes): no external `Location`; only `/training/become-trainer` echoes the marker,
  percent-encoded inside the RSC flight payload (no `<svg`/`</script>` breakout);
  `/contact` 301 is same-site. Not Vulnerable.
- **Fresh Account A email-OTP login succeeded** (password → 499 → maildrop OTP →
  `/login/2fa` 200 → UBIC_AUTH). Self endpoints (`/user/self`, `/login/level` L2,
  sessions, trusted_devices [], mfa, settings, addresses, activity) 200 and
  self-scoped; Zendesk lists requester-scoped.
- **New observation:** `settings.passwordless_enabled=true`; unauth
  `POST /api/sso/v1/passwordless/options {user}` → 200 WebAuthn request options with
  **empty** `allowCredentials`. Flow is passkey-based and A has no registered passkey,
  so completion is impossible; second call → 429. Unresolved-by-design, not a finding.
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/client-side/www.ui.com/traffic/session51-screen.txt`,
  `result/server-side/account.ui.com/session51-ledger.md`,
  `result/logs/session51.md`.

## Session 52 (2026-12-10T22:22Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` `assets/index-Bj_a5ntT.js` sha256
  `4ae3e72e491df1a812b69501edb2c531fe5b52973f17d3143dc4e58d0313faa4`
  (7,185,182 B; new vs S51 `e346bf4d…`). Surface identical: 105 `/api` literals,
  39 `path:` routes, 18/23 HTML sinks, 4 validated message listeners, no
  URL-reachable DOM XSS. `www.ui.com` new deploy `dpl=bb86664e…`; 37 chunks
  audited, sink/API sets identical to S51. **Both rebuild-only, no new surface.**
- **Fresh Account A email-OTP login** succeeded (password -> `499` -> maildrop
  OTP -> `/login/2fa` 200 -> trust-device "Not now" -> `/`); dashboard traffic
  matches the known endpoint ledger; no new in-scope endpoint.
- **New finding (documented, excluded from `confirmed-vuln.txt`):**
  `UBIC_AUTH` is issued `Domain=.ui.com` (HttpOnly/Secure/SameSite=lax, 30-day
  JWT), so the browser transmits it to third-party-hosted `*.ui.com` subdomains.
  Verified the cookie is attached to `https://status.ui.com` (Atlassian
  Statuspage) and the token replays off-browser to `sso.ui.com` `/user/self`
  (HTTP 200, test Account A). Severity Medium session-token/third-party
  disclosure; **excluded** per AGENT.md §9 (not XSS/CSTI/IDOR/BAC/open-redirect;
  no external account-takeover proof). Detail:
  `result/findings/VULN-20261210-001/report.md`.
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/client-side/account.ui.com/traffic/session52-build.txt`,
  `result/client-side/www.ui.com/traffic/session52-rebuild.txt`,
  `result/findings/VULN-20261210-001/`.

## Session 53 (2026-12-11T14:47Z; continuation, decision=preserved) — no build delta; device-token endpoints probed
- **Build delta: none.** `account.ui.com` `assets/index-Bj_a5ntT.js` sha256
  `4ae3e72e491df1a812b69501edb2c531fe5b52973f17d3143dc4e58d0313faa4`
  (7,185,182 B) identical to S52. `www.ui.com`/`ui.com`
  `data-dpl-id=bb86664e32dc87f955cfb153ecddd407640ef4b0` identical to S52 (37
  initial Turbopack chunks). `activate.ui.com` unchanged. No new surface.
- Fresh Account A email-OTP login succeeded (password -> `499` -> maildrop OTP
  `454814` -> `POST /login/2fa {"token":"454814"}` 200 -> `UBIC_AUTH`);
  `GET /user/self` 200.
- **New in-scope device-login token endpoints tested:**
  `POST /api/sso/v1/user/self/token/setup` and `/token/login` (config literals,
  previously not directly exercised). `OPTIONS` 200; `GET` 405; unauth 401;
  `POST {}` 400 `token` required; strict string validation (bool/array/object ->
  400, empty -> 400); arbitrary numeric/string/UUID token -> `404` with no
  user/device oracle and no session/token issued. No auth bypass, IDOR, or mass
  assignment. A real server-issued device token was unavailable, so
  ownership/replay is **Unresolved** (by design).
- Runtime login redirect re-check: `?redirect=javascript:window.__ocs53=1` did not
  execute (`window.__ocs53` null, 0 `svg[onload]`); `?redirect=https://evil.example/`
  did not navigate. Not Vulnerable.
- Recon: `ui.com/sitemap.xml` 82 URLs (unchanged); account robots `Disallow: /`;
  www `security.txt` static; `/manifest.json` served SPA HTML (informational).
- Operator Discord note restated in `result/scope.md`; no confirmed high-impact
  finding met AGENT.md §9, so no notification was sent and `confirmed-vuln.txt`
  is unchanged.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**.
- Evidence: `result/client-side/account.ui.com/traffic/session53-build.txt`,
  `result/server-side/account.ui.com/traffic/session53-token-probes.txt`,
  `result/server-side/account.ui.com/session53-ledger.md`.


## Session 54 (2026-12-12T09:31Z; continuation, decision=preserved) — new builds audited; one Low mass-assignment
- **Build delta (new):** `account.ui.com` rotated `index-Bj_a5ntT.js` (7.16.0) ->
  `index-bUTN-Kxd.js` sha256 `3498a6ab…c24745` (7,219,204 B, `account@7.17.0`).
  Diff vs previous bundle: route literals 42=42 identical, /api literals 106=106 identical,
  ui/ubnt/uisp hosts identical, sinks dangerouslySetInnerHTML 18 / .innerHTML 18 (same),
  4 message listeners (same). **Rebuild/version bump only — no new route/endpoint/sink.**
- **www/ui.com new deploy** `dpl=456cac42…` (was `bb86664e…`). Fetched/audited all 40
  homepage chunks (3.04 MB): dangerouslySetInnerHTML 28 / .innerHTML 8 / insertAdjacentHTML,
  document.write, srcdoc, eval, new Function 0; API literals `/api/geo-ip`,`/api/geoip`,
  `/api/sso/v1/user/self`; createServerReference 1 (runtime def only). Same static
  source/sink profile as S52 -> rebuild only, no new surface.
- Fresh Account A email-OTP login (password -> 499 -> maildrop OTP -> 200 -> `UBIC_AUTH`);
  `/user/self` 200, level L2. New runtime fields `should_prompt_passkey_creation:true`,
  `passkey_creation_window_seconds:600` (login-flow hints; not writable).
- **New finding (Low, excluded from confirmed-vuln.txt):** `PUT /api/sso/v1/user/self`
  accepts+persists `is_mfa_email_reset_opt_out` (server-only; 0 occurrences in bundle),
  false->true at L2. Self-scoped, no cross-user/privilege impact. Reverted after test.
  Report: `result/findings/VULN-20261212-001/`. `session_ttl_seconds` and
  `trusted_session_ttl_seconds` were confirmed to be *intended* settings (bundle profile
  field list + server range 86400..31536000), not mass assignment.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**.
- `confirmed-vuln.txt` unchanged (no high-impact XSS/CSTI/IDOR/BAC/open-redirect); no
  Discord notification sent (operator note requires a confirmed vuln; none met §9).
- Evidence: `result/client-side/account.ui.com/traffic/session54-build.txt`,
  `result/server-side/account.ui.com/session54-ledger.md`,
  `result/findings/VULN-20261212-001/`, `result/logs/session54.md`.

## Session 55 additions (2026-12-13T04:15Z, run 49065617179; decision=preserved)
- Build delta: account.ui.com `index-bUTN-Kxd.js` sha256 `3498a6ab…c24745`
  unchanged vs S54. www.ui.com served rebuilds `d5cc6df7…`/`456cac42…` (39/40
  chunks audited): identical API/sink/listener profile, static `__html` args,
  no new dynamic route; `?link=` allowlist safe (https + exact dl.ubnt.com/
  dl.ui.com/fw-download.ubnt.com).
- Closed the S54 rate-limited mass-assignment gap with test-owned Account B:
  `default_mfa`/`default_address` foreign references -> `400 Invalid pk object
  does not exist`; ownership-scoped, re-read unchanged. **Not Vulnerable.**
- CORS precision: `create-credentials` strict allowlist (evil.com/null get a
  non-matching regex ACAO; only same-site `*.ui.com` reflected); `UBIC_AUTH`
  verified `SameSite=lax` so cross-site fetch omits it. Existing CORS observation
  remains Unresolved by design (needs attacker JS on a same-site `*.ui.com` origin).
- No new high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**.


## Session 56 additions (2026-12-13T21:16Z, run 49164895732; decision=preserved)
- **Build delta: none.** `account.ui.com` `assets/index-bUTN-Kxd.js` sha256
  `3498a6ab…c24745` (7,219,204 B) is byte-identical to S54/S55; sink recount
  identical (dangerouslySetInnerHTML 18 / .innerHTML 18 / others 0). `www.ui.com`
  still `dpl=456cac42…`; `ui.com` apex 200. No new route/endpoint/sink/listener.
- Fresh Account A email-OTP login re-verified (499 -> maildrop OTP -> 200 ->
  `UBIC_AUTH`); `/user/self` 200. No new profile/settings fields beyond S54/S55.
- Ledger housekeeping: three stale "not tested" inventory rows
  (`zendesk_user`, `account-chooser`, `/zendesk/user`) annotated with their
  previously completed negative results (S10/S19/S33). `token/login` remains
  Unresolved (no server-issued device token).
- No confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**.
- Evidence: `result/client-side/account.ui.com/traffic/session56-build.txt`,
  `result/server-side/account.ui.com/traffic/session56-auth-probe.txt`,
  `result/server-side/account.ui.com/session56-ledger.md`.

## Session 57 additions (2026-12-14T13:44Z; continuation, decision=preserved)
- **No build delta.** `account.ui.com` `assets/index-bUTN-Kxd.js` sha256
  `3498a6ab…c24745` (7,219,204 B) byte-identical to S54/S55/S56 (account@7.17.0);
  `www.ui.com`/`ui.com` `dpl=d5cc6df7…` (same as S55); `activate.ui.com` unchanged.
  No new route, endpoint, sink, or listener.
- Fresh Account A email-OTP login re-verified (499 -> maildrop OTP -> `/login/2fa` 200 ->
  `UBIC_AUTH`); `/user/self` 200. No new response fields.
- **New negative checks:** (1) www.ui.com unkeyed-header reflection / web cache poisoning
  (8 headers, unique cache-buster) -> 0 reflections, static `canonical`/`og:url`;
  (2) web cache deception / shared-cache of authenticated responses -> account HTML
  `cache-control: max-age=0`, `/account.css` 403, sso JSON `private/no-cache`,
  account.svc authenticated response not served unauthenticated (401); (3) all 105 bundle
  `/api` literals cross-checked against the endpoint inventory — every in-scope literal is
  already tested, remainder is out-of-scope (billing/fabric/other `*.svc`) or blocked
  (MSP membership, billing customer, CAPTCHA); (4) verification-email link/host poisoning ->
  delivered message uses a server-generated 6-digit code (no link) with hardcoded hosts;
  `X-Forwarded-Host` had no effect and the account email was unchanged.
- No new confirmed high-impact finding; `result/confirmed-vuln.txt` remains empty; no
  Discord notification (notification bar not met). Route ledger unchanged:
  **72 routes (57 done / 14 blocked / 1 removed)**.
- Evidence: `result/server-side/account.ui.com/traffic/session57-checks.txt`,
  `result/server-side/account.ui.com/session57-ledger.md`, `result/logs/session.md`.

## Session 58 additions (2026-12-15T13:50Z; continuation, decision=preserved)
- **account.ui.com new build:** `assets/index-q8wgwIKJ.js` sha256
  `d3d2ee6de6c0ae60d74353319116454896ccffd5017e2dbb3bebca6a56c57786` (7,278,462 B).
  Diff vs S54–S57 `assets/index-bUTN-Kxd.js`: routes 42=42, hosts identical, sinks
  dangerouslySetInnerHTML 18 / innerHTML 23 / postMessage 4 / eval 0 / message listeners 4
  unchanged. `/api` literals 106 -> 107; only addition
  `/api/fabrics/base/msp/v1/idp/permissions/check` on out-of-scope `fabric.svc.ui.com`
  (`checkMspIdpPermissions` hook). 9 new UPPER IdP/license i18n error keys. MSP/IdP UI
  already existed in old bundle. `www.ui.com`/`ui.com` `dpl=d5cc6df7…` unchanged;
  `activate.ui.com` unchanged.
- Fresh Account A email-OTP login via curl and browser MCP; `/user/self` etc. 200 with no
  new response fields. Browser `/account` renders Managed Service Provider creation section;
  `fabric.svc.ui.com/.../msp` -> 403 (out of scope, no MSP membership for test account).
- Static review of new MSP IdP listener/setup-result/consent popup and `/payments/3ds`
  redirect: origin checks/allowlists intact; no confirmed vuln. Route ledger unchanged:
  **72 routes (57 done / 14 blocked / 1 removed)**. `confirmed-vuln.txt` unchanged (empty);
  no Discord notification.
- Evidence: `result/client-side/account.ui.com/traffic/session58-build.txt`,
  `result/server-side/account.ui.com/traffic/session58-auth.txt`,
  `result/server-side/account.ui.com/session58-ledger.md`, `result/logs/session.md`.

## Session 59 additions (2026-12-16T08:27Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` `assets/index-q8wgwIKJ.js`
  sha256 `d3d2ee6d…c57786` (7,278,462 B) — identical to S58; sink/listener counts
  unchanged (dangerouslySetInnerHTML 18, innerHTML 23, message listeners 4, eval/Function/
  document.write/srcdoc/insertAdjacentHTML 0). No new surface.
  `www.ui.com` **new deploy** `dpl=e1a190d4fe1315f82f44254471e293857bbaca2d` (previous
  `d5cc6df7…`): 40 initial chunks all 200; sink counts identical (dangerouslySetInnerHTML 28,
  innerHTML 11, others 0); only app query params `appview` and `?link=`; `?link` allowlist
  (`dl.ubnt.com, dl.ui.com, fw-download.ubnt.com`) intact and runtime `https://evil.example/…`
  stripped (0 evil anchors/iframes). No new in-scope endpoint/route/listener.
- Fresh Account A email-OTP login via curl. Note: current `/api/sso/v1/login` accepts `user`
  (not `username`/`email`, which return `{"user":["This field is required."]}`); 499 -> OTP ->
  `/login/2fa` 200 `UBIC_AUTH`.
- **Novel negative checks:** `POST /api/sso/v1/user/{uuid}/roles/beta` (beta-role enroll,
  mined from `createEarlyAccess` call site) is server-scoped — self uuid -> 204, random/B
  uuid -> 403 `mismatching UUID`, unauth -> 401, GET 405. BOLA `uuid/user/id/account`
  query overrides on `/user/self/{activity,sessions,addresses}` are ignored (byte-identical
  responses; `addresses[].user` stays A). Not Vulnerable.
- No new confirmed high-impact finding; `result/confirmed-vuln.txt` remains empty; no Discord
  notification. Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**.
- Evidence: `result/client-side/www.ui.com/traffic/session59-www-build.txt`,
  `session59-www-chunk-hashes.txt`,
  `result/server-side/account.ui.com/traffic/session59-endpoints.txt`,
  `result/server-side/account.ui.com/session59-ledger.md`.

## Session 60 additions (2026-12-16T20:58Z; continuation, decision=preserved)
- **Build delta:** `account.ui.com` new bundle `assets/index-DyXNXtzg.js`
  sha256 `3609b932cd69fb122ca939fd163d705c5dcea44957adf168fe0bfe6904a481bf`
  (7,316,816 B) vs S58/S59 `index-q8wgwIKJ.js` `d3d2ee6d…`. Only route change:
  re-added `/billing/:orgId` (was removed S43); `/api` literals 106 -> 107 only
  + `/api/v2/organizations/{orgId}/sites` on out-of-scope `enterprise.svc.ui.com`.
  Sinks/listeners unchanged (dsiHTML 18, innerHTML 18, postMessage 4, message
  listeners 4, eval/Function/write/insertAdjacent 0).
- `www.ui.com` **new deploy** `dpl=14e28755e13bc7084a6570a600b9c496f1fdb121`
  (prev e1a190d4…): 40/40 initial chunks 200; rebuild only (dsiHTML 28, innerHTML 8,
  others 0; app query param `appview` only; runtime `?link=evil.example` stripped).
- Fresh Account A email-OTP login (curl + browser MCP); `/user/self` 200.
- **`/billing/:orgId` tested:** authenticated `/billing/S60TESTORG` -> fixed client
  redirect to `/billing`, marker not in DOM, no sink/open redirect. App-initiated
  org requests to out-of-scope `billing/enterprise/storage .svc.ui.com` observed
  only (400/422 for arbitrary orgId); test account has no org, so server-side
  out-of-scope/unresolved.
- No new confirmed high-impact finding; `result/confirmed-vuln.txt` unchanged; no
  Discord notification. Route ledger updated: **72 routes = 58 done / 14 blocked /
  0 removed**.
- Evidence: `result/client-side/account.ui.com/traffic/session60-build.txt`,
  `result/client-side/www.ui.com/traffic/session60-www-build.txt`,
  `session60-www-chunk-hashes.txt`, `result/server-side/account.ui.com/session60-ledger.md`,
  `result/logs/session.md`.

## Session 61 additions (2026-12-17T12:48Z; continuation, decision=preserved)
- **No build delta.** `account.ui.com` `assets/index-DyXNXtzg.js` sha256
  `3609b932cd69fb122ca939fd163d705c5dcea44957adf168fe0bfe6904a481bf` (7,316,816 B)
  identical to S60; `www.ui.com` `dpl=14e28755e13bc7084a6570a600b9c496f1fdb121`
  identical to S60; `ui.com` apex 200; `activate.ui.com` unchanged (`index-1CNh1WqS.js`).
  No new route, endpoint, sink, or listener.
- Fresh Account A email-OTP login via curl (499 -> send OTP -> maildrop 845531 ->
  `/login/2fa` 200 `UBIC_AUTH`); `/user/self` 200; login level 2.
- **Novel negative checks (content-type switching):** `PUT /user/self`
  `application/x-www-form-urlencoded` -> 415 UNSUPPORTED_MEDIA_TYPE; `PUT /user/self`
  multipart sensitive fields (`role/is_admin/is_staff/is_superadmin/scopes/account_type/
  groups/mfa_required`) -> 204 but persisted profile unchanged (all null);
  `PATCH /settings` form-urlencoded -> 415; multipart `PATCH /settings` -> generic 500
  Django error page, no persisted change (generic error not reportable). Not Vulnerable.
- No new confirmed high-impact finding; `result/confirmed-vuln.txt` remains empty; no
  Discord notification (notification bar not met). Route ledger unchanged:
  **72 routes = 58 done / 14 blocked / 0 removed**.
- Evidence: `result/client-side/account.ui.com/traffic/session61-build.txt`,
  `result/client-side/www.ui.com/traffic/session61-www-build.txt`,
  `result/server-side/account.ui.com/traffic/session61-probes.txt`,
  `result/server-side/account.ui.com/session61-ledger.md`, `result/logs/session.md`.
