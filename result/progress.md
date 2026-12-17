# Route Testing Progress — account.ui.com

- Total UI routes discovered: 37
- Fully tested: 22
- Partially tested: 0
- Blocked: 15 (missing billing customer/org, emailed token, attestation/passkey,
  or server-issued state; see `result/inventory/routes.md`)
- All-scope `testing-inventory.json`: 57 routes = 39 `account.ui.com` + 15
  `www.ui.com`/`unifi.ui.com`/`activate.ui.com` + 3 legacy www data-request routes; 42 done / 15 blocked (Session 31).

Session 3 run: 42850898064, started 2026-11-10T16:05:19Z.
Session 4 run: 42920600593, started 2026-11-10T23:09:28Z (scheduled, resume/preserved).

## Fully tested
- `/login` — email + password works; `POST /api/sso/v1/login` `{user,password}` → `499 required:2fa`; rate limiting (`429`) observed. Pre-MFA response leaks account UUID + MFA metadata (VULN-20261110-002).
- `/login/mfa` — email OTP accepted by `POST /api/sso/v1/login/2fa` `{token}`; wrong tokens `403 INVALID_CREDENTIAL`; throttled after ~7 attempts (`429`, `retry_after`). No practical brute force.
- `/reset-password` — send-reset requires reCAPTCHA (`CHALLENGE_RECAPTCHA_TOKEN_REQUIRED`). Blocked.
- `/reset-password/password-reset-uuid/:uuid` — confirm is `PUT /api/sso/v1/verify/password/{uuid}` `{password}`; user UUID is NOT the path token (404). Needs emailed reset id.
- `/account` — `GET/PUT /api/sso/v1/user/self`; mass-assignment of `role/roles/is_admin/permissions/accounts` ignored; `email` change rejected.
- `/security` — MFA list, sessions, trusted devices, addresses; cross-account ids protected (404/405/no-op). Backup-code re-mint endpoint tested (VULN-20261110-003).
- `/requests` — Zendesk ticket list/create; own tickets only.
- `/requests/:ticketId` — cross-account comments `403 FORBIDDEN`; comment write requires `x-captcha-token`.
- `/login/change-email` — legacy change-email is `/user/self` scoped; `/legacy/.../email/send` → `403 AUTHENTICATION_FAILED`; modern `/email/verify/send` validates uniqueness.
- `/search` (API) — unauthenticated account existence oracle on `/api/sso/v1/search/email|username` (VULN-20261110-001).

## Partially tested / blocked
- `/register` — `POST /api/sso/v2/users` → `403 CHALLENGE_RECAPTCHA_TOKEN_REQUIRED`.
- `/billing` (+ `/invoices`, `/payments`, `/subscriptions`) — no billing customer/orgs; `404 Customer not found` / `[]`.

## Pending
See `result/inventory/routes.md`. Remaining: `/profile` (redirects to `/account`),
`/security/suspicious/confirm`, `/switch`, `/logout`, `/idp/login-result`,
`/msp/idp/setup-result`, `/activate`, `/login/trust-device`, `/login/create-passkey`,
`/verify*`, support forms, backups.

## Candidate / confirmed-low issues
- `sso.ui.com` reflects any `*.ui.com` Origin with `Access-Control-Allow-Credentials: true`
  (needs an attacker-controlled `*.ui.com` origin). `result/findings/cors-credentialed-reflection.md`.
- VULN-20261110-001 — unauthenticated email/username existence oracle (Low, excluded from confirmed-vuln).
- VULN-20261110-002 — pre-MFA login response leaks account UUID/MFA metadata (Low, excluded).
- VULN-20261110-003 — 2FA backup-code re-mint, CSRF-shaped simple request, no re-auth (Low, excluded).

## No confirmed high-impact vulnerability this session
JWT `alg:none` forgery rejected; pre-MFA session cannot reach `/user/self/**`;
`shopify_login` redirects to a fixed host; CORS only reflects `*.ui.com`.

## Session 4 (2026-11-10T23:09Z) — completed checks

### Newly completed routes
- `/login/trust-device` — `POST /api/sso/v1/user/self/device {device_id}` -> `204`; UI trust flow after MFA; trusted-session TTL 31536000s.
- `/verify` and `/verify/verification-code/:uuid` — auth redirects to `/`; `PUT .../verification-code/{uuid}` -> `404` for user UUID, zero UUID, and `1`; token is the emailed request id, not the user UUID.
- `/security/suspicious/confirm` — inspect/confirm require the emailed `confirm_token` field (a wrong `token` body fails validation); decisions are validated; tokens are unguessable.
- `/switch` — logout + `login_hint`; `redirect` validated by `AC()` (http/https, registrable domain in `ui.com`/`ubnt.com`/`uisp.com`); no arbitrary external open redirect.
- `/activate` — client-side `window.location.replace(activate.ui.com)`; no user-controlled sink.
- `/logout` — `GET` (and `POST`) `/api/sso/v1/logout` clears `.ui.com` auth cookies with no CSRF token. New low finding VULN-20261110-004.
- `/msp/idp/setup-result` — `postMessage` uses `targetOrigin = window.location.origin`; safe.
- `/supportform`, `/supportform-umr`, `/mysupport` resolve to `/requests`; `/supportform-uisp` is an external UISP support link.
- `/backups` — `cloudaccess.svc.ui.com` hosts/backups empty for the test account.

### Additional negative results / protections confirmed
- Assurance levels: `GET/POST/DELETE /api/sso/v1/user/self/login/level`; L2 lasts 1800s. Level 1 -> `499 L2_REQUIRED` for email change, add email authenticator, password/username change, picture upload, and backup-code minting.
- Cross-account object access (A objects from B): addresses `PUT/DELETE`, session delete, trusted-device delete, MFA delete/send all `404` (ownership checks hold).
- `/api/sso/v1/user/{uuid}/roles/beta` -> `403 "mismatching UUID"` when the path UUID is not the session user.
- `/api/sso/v1/user/self/activity` ignores a `uuid` query parameter (self-scoped).
- Picture upload: SVG -> `415`; raw PNG -> stored at `account-cdn.svc.ui.com/<uuid>` and served `image/png`; a PNG body with `Content-Type: text/html|text/plain` returns a URL but the object is `AccessDenied` (no content-type control, no stored XSS).
- `POST /api/sso/v1/mfa/webauthn/options` -> `404 "User or verified keys not found"` (no passkeys); registration not reachable.
- Password reset: server requires `_ubiquiti_private_key`, `captcha`, and `apple_devicecheck_token`; invalid captcha -> `403`; spoofed `Host` -> CloudFront `403`.
- CORS: `cloudaccess.svc.ui.com` also reflects any `*.ui.com` Origin with credentials and allows write methods; wildcard `*.ui.com` serves the fixed "UniFi Site Manager" SPA from S3 (no writable path / Host reflection). Impact still unresolved.

### Correction
- VULN-20261110-003 (backup-code re-mint) is not reproducible at assurance level 1 (`499 L2_REQUIRED`); the original test was at L2. Report updated; severity Informational.

### Additional observations (not findings)
- `account.ui.com` CSP: `frame-ancestors 'self' *.ui.com uic.uidev.tools *.uic.uidev.tools`
  (third-party `uidev.tools` namespace is trusted for framing) alongside
  `X-Frame-Options: SAMEORIGIN`. `uic.uidev.tools` and arbitrary subdomains resolve to
  CloudFront but return `403` with no served content, so no clickjacking PoC was possible.
- `script-src` allows `*.ui.com`/`*.ubnt.com` plus `'unsafe-inline'`; wildcard `*.ui.com`
  serves a fixed SPA, so this is only exploitable with an injection on some `ui.com` host.

## Session 5 (2026-11-11T05:51Z, run 42968379409) — www.ui.com + deeper bundle audit

- Total UI routes discovered across both apps: 38 (37 account + 1 www home).
- Fully tested this session: `https://www.ui.com/` (client-side) and a full-bundle sink
  re-audit of the `account.ui.com` SPA. No new high-impact vulnerability.
- `www.ui.com` (marketing microsite): no URL/query-driven DOM source, no external
  redirect sink (only static-config `vg`), `dangerouslySetInnerHTML` uses bundled i18n
  strings, no in-scope postMessage listener. Status: Done.
- account.ui.com bundle (SHA256 `29983e5e...855c18a`): 7.1 MB single bundle.
  - 18 `dangerouslySetInnerHTML`: 17 React/Radix/attribute internals + 1 app-level
    Zendesk `html_body` renderer (`WLt`, ~offset 6404335) via `html-react-parser`.
  - No DOMPurify/sanitize-html/xss library present -> candidate VULN-20261111-001,
    Unresolved/self-XSS (comments are own-ticket scoped; cross-account 403).
  - 4 `message` listeners: Sentry (same-window), axios (same-window), Megaphone
    (`source===parent` + `https` + `AC()` allowlist + Zod schema), MSP IdP (exact origin).
  - All `location.href/replace/assign` redirect sinks gated by `AC()` (http/https +
    registrable domain in ui.com/ubnt.com/uisp.com). No open redirect.
- Re-confirmed `POST /api/sso/v1/login/email` is an unauthenticated
  `user_exists` + `login_methods` oracle (unknown user -> 400). Same excluded class as
  VULN-20261110-001.
- Re-tested CORS origin matcher for suffix bypass: `https://ui.com.evil.com` and
  `https://account.ui.com.evil.com` are rejected; only real `*.ui.com` https origins
  are reflected. No escalation of the existing CORS observation.

### Route completion status (this session)
- `/` on `www.ui.com` — client-side Done; server-side no new in-scope API — Done.
- `account.ui.com` — remains as prior sessions (21 done, partial/blocked unchanged);
  this session added the deep JS audit rather than re-visiting already-tested routes.

## Session 6 (2026-11-11T14:02Z, run 43034033571) — targeted auth/rate-limit checks

No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Newly tested / resolved
- Login-token flow: `POST /api/sso/v1/user/self/token/setup|login` require `{token}`;
  random/known-invalid values -> `404`; unauthenticated -> `401`. No call sites in the
  SPA bundle beyond config. Not reproducible without a valid external login token.
- Change-email flow: route/UI gated by pre-MFA `user.email_changeable`, which is absent
  for A/B (both verified). Pre-MFA `UBIC_2FA` request -> `403 PERMISSION_DENIED`;
  authenticated request -> `403 AUTHENTICATION_FAILED` even at L2 and with the correct
  password. `PUT /user/self` cannot set `email_changeable`. Remains blocked.
- Pre-MFA authorization matrix (B `UBIC_2FA`): self/settings/sessions/trusted_devices/
  device all `401/403`; POST device/trusted_devices/sessions -> `403`. No pre-MFA data
  leak or trust-device bypass.
- Cross-account OTP confusion: B's fresh email OTP submitted to A's pre-MFA session ->
  `403 INVALID_CREDENTIAL`. OTP is correctly bound to the login session/user.
- JWT key confusion: HS256 tokens signed with the RS256 public key (PEM, modulus,
  base64, JWKS, kid variants) -> `401`. JWKS/OpenID metadata exposes RS256 only.
- Account deletion: B `DELETE /user/self` with wrong password -> `499 L2_REQUIRED`;
  account intact. L2 wrong-password upgrade -> `403 INVALID_CREDENTIAL`; correct
  password -> `200 level:2`.
- Zendesk cross-account read: A can read only A's closed ticket/comments; B's -> `403`;
  B likewise cannot read A's closed ticket.
- Zendesk create rate limit: both A and B remain at `x-ratelimit-remaining: 0`.
  Reset times observed: B `1794410373` (~15:19Z), A `1794410691` (~15:24Z).
  Bypass attempts via `X-Forwarded-For`/`X-Real-IP`/`CF-Connecting-IP`/`True-Client-IP`,
  body `requester`/`requester_id`, trailing slash, `%2F`, case, and query variants all
  still returned `429`; alternate unmatched paths returned generic `404` with the
  separate 1000/min limit.
- Zendesk comment captcha: fresh in-page `grecaptcha.enterprise.execute` token for
  action `ZENDESK_CREATE_TICKET_COMMENT` still -> `403 Did not pass reCAPTCHA validation`.
  Headless/automation score is likely the blocker; no server-side bypass found.
- Exposed `GOOGLE_RECAPTCHA_SECRET_*` constants are used as reCAPTCHA **site keys**
  (`enterprise.execute`/`render` sitekey), not server secrets; not a finding.

### Still blocked
- Stored XSS in Zendesk ticket `html_body` cannot be exercised until the per-account
  ticket-create rate limit resets (A ~15:24Z, B ~15:19Z); comments also require a
  reCAPTCHA token that the headless browser cannot obtain in this environment.
- No third test account: registration reCAPTCHA token is rejected
  (`CHALLENGE_RECAPTCHA_TOKEN_REQUIRED`) for the same reason.

## Session 7 (2026-11-12T00:28Z, run 43127366314) — Zendesk/sso re-test + Site Manager

No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Newly tested / resolved
- Zendesk `search_tickets` / `search_ccd`: require header `x-captcha-token`; without it
  `400 "reCAPTCHA token was not provided"`. `grecaptcha` is not present on the home page.
  Blocked (same headless-captcha limitation).
- Zendesk ticket `requester` mass assignment: created ticket `6138711` with
  `requester.email` = Account B -> backend ignored it; `requester_id` stayed A
  (`44644434942359`). No cross-account injection.
- Zendesk ticket-list IDOR via query params: `?requester_id=`, `?user_id=`, `?email=`,
  `?page=` are all ignored (returns A's tickets only). `tickets/closed` likewise.
- Zendesk `html_body` stored XSS (VULN-20261111-001): user HTML is escaped server-side
  (`&lt;b&gt;`, `&lt;img ...&gt;`) in `html_body`, the field the SPA parses -> **Not
  Vulnerable**. Report + evidence updated; removed from candidates.
- sso probes (as A, L2): `/legal` 200; `/account-chooser` 200 (opaque_id
  `612ef234-...`); `/v2/password-strength` 400 min_length 12; `/v1/password-strength`
  200; `/user/self/roles` 200; `/user/self` 200. `/chat/messaging/jwt` 404.
- IDOR `/api/sso/v1/user/{B-uuid}` and variants -> `403 mismatching UUID`/404.
  `GET /user/self/2fa` -> `409 MFA_ALREADY_ENABLED`; `/2fa/reset` -> 404.
- `/idp/login-result`: `POST /api/sso/v1/idp/login-result {code,state}` -> `400
  STATE_MISSING` for arbitrary/empty state; requires a server-issued state. Blocked.
- `/login/create-passkey`: WebAuthn registration route; no reachable unauthenticated
  flow (`/mfa/webauthn/options` 404). Not a vuln.
- New in-scope surface: wildcard `*.ui.com` serves the "UniFi Site Manager" SPA.
  Bundles audited in `/tmp/unifi`: one app-level `dangerouslySetInnerHTML` (release-notes
  blocks from API); no `innerHTML`/`document.write` in app bundles; postMessage bridge
  `portal:account-bridge` validates `.ui.com` origin; `navigation.requested` requires
  `host==="unifi"` + path `/`-prefixed non-`//`. No DOM XSS/open redirect found.
- `POST https://cloudaccess.svc.ui.com/create-credentials` mints AWS STS credentials
  for the session user. Confirmed in-browser from `https://evil.ui.com` (a `*.ui.com`
  origin): `200` + readable `accessKeyId/secretKey/sessionToken`. CORS reflects any
  `*.ui.com` origin with credentials. `identityId`/`role`/`orgId` body or
  `X-Identity-Id` header cannot be overridden. Still requires attacker-controlled
  `*.ui.com` content -> Unresolved. See `findings/cors-credentialed-reflection.md`.
- `enterprise.svc.ui.com` / `fabric.svc.ui.com` also reflect `*.ui.com` (out of scope;
  observed only, recorded in `out-of-scope.txt`).

### Route completion status (this session)
- `/requests`, `/requests/:ticketId`, `/idp/login-result`, `/login/create-passkey`:
  tested / resolved (Zendesk search remains captcha-blocked).
- Site Manager (`unifi.ui.com` + wildcard `*.ui.com`): client-side bundle audit done;
  no in-scope high-impact flow. New API surface documented.
- Totals unchanged: 38 routes; no new high-impact finding.

## Session 8 (2026-11-13T19:31Z, run 43492795808) — remaining API edges

No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Newly tested / resolved
- Passwordless API (previously untested, config-only in bundle):
  `POST /api/sso/v1/passwordless/options` requires `{user}` and
  `POST /api/sso/v1/passwordless/login` requires a credential payload. Both returned
  `429 RATE_LIMITED` (`retry_after:0`) with schema-valid bodies; no bypass attempted
  per rate-limit policy. No SPA call site. Marked blocked.
- `account.svc.ui.com` Zendesk proxy: unauthenticated requests -> `401 UNAUTHORIZED`;
  path-traversal/encoding variants (`..`, `%2e%2e`, `..%2f`, `..;/`, `%00`, `//`) gave
  no auth bypass (401/400/404).
- `GET /api/sso/v1/legal` paramless, returns revision strings only (no reflection).
- Read-only: `account-cdn.svc.ui.com` bucket root / `?list-type=2` -> `403 AccessDenied`
  (out-of-scope asset, observed only). `secure-uploads.ui.com` is a SendSafely instance
  (third-party, observed only).

### Still unresolved
- Credentialed CORS on `sso.ui.com` / `cloudaccess.svc.ui.com` remains unresolved; still
  requires attacker-controlled `*.ui.com` content (none found).
- Passwordless flow unverified due to rate limiting.

## Session 9 (2026-11-14T06:20Z, run 43564092459) — SSO jwt/path endpoints

No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Newly tested / resolved
- `GET /api/sso/v1/jwt/token` -> 200 HS512 JWT for self (`uuid`,`is_verified`,`exp`,
  `ui_session_id`). Requires browser UA at the edge. `?redirect=` 302s to
  `sso.ubnt.com/.../login/<jwt>?redirect=...`; target restricted to `*.ui.com`
  (external/relative/scheme-relative/javascript all rejected). ubnt second hop 404.
- Path-based `GET/POST /api/sso/v1/user/{uuid}/address`,
  `GET/POST .../console_groups`, `GET /api/sso/v1/user/{uuid}` -> `403 mismatching UUID`
  for other users. POST `/address` ignores body `user` (writes to self). No IDOR.
- `GET /api/sso/v1/account-chooser?<param>` -> `{"accounts":[]}` (empty); 429 after
  several calls; POST 405. No account info disclosure.

### Still unresolved
- Credentialed CORS on `sso.ui.com` / `cloudaccess.svc.ui.com`: still needs an
  attacker-controlled `*.ui.com` origin (none found; `Origin: null` not reflected).
- Site Manager `cloudaccess.svc.ui.com` `/api/v1/*` requires AWS SigV4 (STS creds from
  `/create-credentials`); plain cookie -> 403 "Missing Authentication Token". Test
  account has no hosts/sites, so low expected yield.

## Session 10 (2026-11-14T13:45Z, run 43599586173) — SSO self-service + Site Manager

No new confirmed high-impact vulnerability; `confirmed-vuln.txt` unchanged.

### Newly tested / resolved
- `PATCH /api/sso/v1/user/self/settings` (PUT/POST 405): `passwordless_enabled` persists;
  `role/is_admin/uuid/suspicious_detection/email/username` ignored. No mass assignment.
- `GET/POST/DELETE /api/sso/v1/user/self/login/level` and `POST .../level/refresh`:
  L2 re-auth is password-only by design; refresh returns 200 at L2, `499 L2_REQUIRED`
  at genuine L1, 401 pre-MFA. `DELETE .../level` is a no-op (corrected prior note).
- `POST /user/self/email/verify/send {email}` -> 204 sends a code to the new address;
  already-used address -> 400 "must be unique". Confirm route not found (404 probes).
- `POST /user/self/zendesk_user` -> 200 empty; body ignored; `account.svc` Zendesk email
  unchanged (self-scoped).
- `POST /user/self/2fa/backup {}` at L2 -> 201 rotates codes (VULN-20261110-003;
  informational, needs L2). `POST /user/self/mfa` and `/user/self/roles` -> 405.
- `POST /suspicious/confirm/inspect` -> 400 `confirm_token` required (emailed token).
- Pre-MFA `UBIC_2FA` replay as `UBIC_AUTH` -> 401; no MFA bypass.
- Wildcard `*.ui.com`: 302 to `account.ui.com/login` unauthenticated; fixed Site
  Manager SPA when authenticated. CORS reflects only real `*.ui.com` https origins.
- `cloudaccess.svc.ui.com` SigV4 access solved (`/create-credentials` STS + signed
  requests): `/api/v1/hosts`, `/devices`, `/sites`, `/invitations?type=all` all empty;
  no IDOR. `/api/v1/invitations` is 404 (correct path is `/invitations`).
- Site Manager SPA (13 MB) re-audited: no new app-level HTML/JS sink.

### New candidate
- VULN-20261114-001 (Unresolved): invite deep-link `?role=` (admin|owner) is forwarded
  into `POST cloudaccess.svc.ui.com/confirm-invitation` body; server trust unverified
  because the test account has no invitation. `result/findings/VULN-20261114-001/`.

## Session 11 (2026-11-14T22:15Z, run 43647019119) — www.ui.com refresh + activate device-login

No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Newly tested / resolved
- `www.ui.com` refreshed bundle `index-Dyxt5MIq.js` (934 KB); 87 chunks downloaded
  to `/tmp/ui11/all/` and swept for sources/sinks.
- Marketing inputs inert or validated: `?product_line=` not reflected;
  `/download/releases|software/:slug` reach only React `<Head>` (escaped meta, no
  `innerHTML`); `download-started?link=` requires https + host allowlist
  (`dl.ubnt.com`, `dl.ui.com`, `fw-download.ubnt.com`); `?s=`/`?l=` are enum-validated
  then stripped (no open redirect); `appview=true` is layout-only.
- `www.ui.com` login redirect is built from `window.origin` (fixed host); account SPA
  re-validates via `AC()` (registrable domain in allowlist, http/https). No open redirect.
- All app `dangerouslySetInnerHTML` on `www.ui.com` are static i18n menu
  descriptions, not URL/API data. `www.ui.com/api/*` are SPA 404 fallbacks (no proxy/SSRF).
- `download.svc.ui.com` (backend of in-scope `/download`; `*.svc.ui.com`, observed
  only): public catalog JSON; slug quote/traversal/wildcard -> uniform 404; `%00` ->
  400; huge `page` -> 500 empty (error handling only); `POST /v1/downloads/search` -> 204.
- `account.ui.com/activate` is a fixed redirect to `https://activate.ui.com`
  (S3 SPA). SPA does not reflect `serial/code/token/redirect/next`.
- New device-login endpoints on `sso.ui.com`: `POST
  /api/sso/v1/user/self/token/setup` (`device_name`) and `/token/login`; both require
  auth (401 unauth). CORS reflects any `*.ui.com` Origin with credentials — extends
  the known credentialed-CORS class; still Unresolved (no attacker-controlled
  `*.ui.com` origin). No authenticated brute-force testing (consent-flow direction
  limits impact; avoid lockout).

### Still unresolved
- Credentialed CORS on `sso.ui.com` / `cloudaccess.svc.ui.com` and now the
  `activate` device-login token endpoints; needs attacker-controlled `*.ui.com` content.
- VULN-20261114-001 invite `?role=` escalation (no pending invitation available).

## Session 12 — 2026-11-15 (run 43683615848)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Session/state recovery
- OTP email delivery to the test maildrop stopped working (A newest mail
  2026-11-14T13:29:26Z; many `/2fa/email` resends returned 200 with a fresh
  `otp_prefix` but no message arrived). Interactive re-login is therefore blocked.
- Recovered still-valid 30-day `UBIC_AUTH` JWTs for test accounts A and B from the
  prior session log (`result/logs/opencode.log`, grep `UBIC_AUTH=`). Tokens verified
  with `GET /api/sso/v1/user/self` -> 200 and expire ~2026-12-11..14. No token values
  are copied into new files.
- L1 -> L2 assurance unlocked with password-only
  `POST https://sso.ui.com/api/sso/v1/user/self/login/level {"password":"..."}`:
  200 `{level:2,time_left_seconds:1800}` and a new `UBIC_AUTH` cookie (old cookie
  remains L1). Saved as `/tmp/A2.jar` / `/tmp/B2.jar`; re-run to extend the 30 min.
  This is documented L2-by-password behavior, not a bypass.
- Browser testing used the recovered cookie injected on `https://account.ui.com`
  (`document.cookie = "UBIC_AUTH=...; domain=.ui.com; path=/; secure; samesite=lax"`).

### Authenticated (L2) authorization matrix
- Own data 200: `/user/self`, `/user/self/sessions`, `/trusted_devices`, `/activity`,
  `/addresses`, `/mfa` (authenticator metadata only), `/roles`; `PATCH settings`
  ignores privilege fields (prior result holds).
- Cross-account UUID swaps (`/user/{B_uuid}/...`, `?uuid=`/`?user=` params) ->
  `403 mismatching UUID` or own data only. No IDOR/BAC.
- Zendesk: own ticket comments 200; A->B and B->A `GET
  /zendesk/comments/{ticket}` -> `403 FORBIDDEN`. No ticket IDOR.
- Pre-MFA `UBIC_2FA` cookie: `/user/self/mfa` GET, `POST /mfa/totp`,
  `POST /mfa/email`, `DELETE /mfa/email/{id}` and `cloudaccess /create-credentials`
  all `401 is not allowed`. Only OTP send is permitted pre-MFA. Pre-MFA
  `/account-chooser` returns the caller's own account (by design, informational).
- MFA email/TOTP add/remove not performed (would alter test-account auth state and
  still require a password-elevated session; expected by design).

### Route completion (authenticated browser)
- `/billing` renders; passive calls: `sso /user/self` 200,
  `billing.svc /api/v2/customers/self/subscriptions?limit=100` 404
  (`Customer not found`), `/api/v2/products` 200, `/invoices/available-years` 404,
  `cloudaccess /api/v1/hosts` 200 empty. `billing.svc.ui.com` remains outside the
  approved component scope, so only UI-observed calls were recorded.
- `/invoices`, `/payments`, `/subscriptions` redirect to `/billing`;
  `/backups` renders Active/Archived with no backups; `/profile` redirects to
  `/account`. Route tally now 22 done / 0 partial / 15 blocked (37 total).

### Client-side refresh
- `account.ui.com` bundle unchanged (`index-BAUIMHQa.js`, sha256 `29983e5e...55c18a`).
- Wildcard `unifi.ui.com` Site Manager SPA is a new build (index last-modified
  2026-11-12; 15 chunks in `/tmp/unifi2/`). Re-audited: only app-level
  `dangerouslySetInnerHTML` remains release-notes blocks; bridge validates
  `new URL(event.origin).hostname.endsWith(".ui.com")` and forces `host === "unifi"`
  for `navigation.requested`; `nf = ${protocol}//${normalizedHost}` keeps
  backslash/absolute-path input on the same host. No new sink or open redirect.

### Still unresolved
- Credentialed CORS on `sso.ui.com` / `cloudaccess.svc.ui.com` (needs attacker-controlled
  `*.ui.com` origin).
- VULN-20261114-001 invite `?role=` escalation (no pending invitation).
- Billing server-side testing (no billing customer; `billing.svc` out of approved scope).

## Session 13 — 2026-11-16 (run 43814022276)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Fresh login / mail
- Maildrop delivery recovered. Account A mobile-Safari-UA login completed:
  password -> `499` MFA challenge -> email OTP `KK947859` -> `/login/2fa` 200 ->
  `UBIC_AUTH` (`SameSite=lax`, HttpOnly, `Domain=.ui.com`, 30 days). No CAPTCHA and
  no suspicious-login email for a new device/UA; chose "Not now" on trust-device.
- `499` login body carries only `user.id`/`default_mfa`; no `email_changeable`.
  `GET /api/sso/v1/account-chooser` -> `200` empty for A and B (no saved accounts).
- `POST /api/sso/v1/jwt/token` -> `404` (removed/renamed) while still rotating a
  fresh `UBIC_AUTH` cookie; `L2` claim is a 2FA timestamp, not expiry.

### Email change
- Legacy `POST /api/sso/v1/legacy/user/self/email/send` with `UBIC_AUTH` ->
  `403 AUTHENTICATION_FAILED`; pre-MFA `UBIC_2FA` -> `403 PERMISSION_DENIED`.
  UI only exposes it when login `499` includes `email_changeable`; not reachable.
- Current profile flow: `POST /api/sso/v1/user/self/email/verify/send {email}`
  -> `204` + 6-digit code to the new mailbox (`opencode-s13`; code `926854`).
  Confirm `PUT /api/sso/v1/user/self
  {email,email_change_verification_code,create_mfa}`.
  - Unique email enforced at request (`400 This field must be unique` for B's email).
  - Code bound to requested email (`400 Email change request not found` when
    confirming B's email with a code sent elsewhere).
  - Pre-MFA `UBIC_2FA` -> `401`; no CSRF via cross-site POST (`SameSite=lax`).
- `PUT /user/self` ignores a supplied `uuid`; only self updated. Test artifact
  `first_name` restored. No IDOR/mass assignment.

### Roles / MFA / Zendesk
- `POST /api/sso/v1/user/{uuid}/roles/beta {}` is self-service: own UUID -> `204`
  adding fixed `Beta Testers`; other UUID -> `403 mismatching UUID`; body
  `role`/`roles` ignored. A retains `Beta Testers` as a test artifact (low impact).
- Cross-account MFA: A on B's email authenticator -> `405` for GET/PUT/POST and
  `404 No EmailAuthenticator matches` for `/send`; B's TOTP -> `404`. Ownership
  enforced.
- Zendesk: B -> A ticket comments `403 FORBIDDEN`, ticket `404`; search still
  reCAPTCHA-gated. No ticket IDOR.

### Client-side
- `account.js` unchanged (`29983e5e...55c18a`). `window.open` sinks use fixed,
  internal, or server IdP URLs; Site Manager `account-bridge` origin check
  (`.endsWith(".ui.com")`) and `navigation.requested` single-slash path check held;
  no attacker-controlled source.

### Inventory reconciliation
- `testing-inventory.json`: 45 routes = 37 `account.ui.com` + 8
  `www.ui.com`/`unifi.ui.com`/`activate.ui.com`; 30 done / 15 blocked. The 37-account
  route tally in prior progress entries is the account-ui subset (22 done / 15 blocked).

## Session 14 (2026-11-17T07:54Z)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Refresh and diff
- `account.ui.com` now serves `index-CYDY7PBp.js` (7,150,439 B, sha256
  `14c9788ebdf32e9a2d9763821836589c4703e5910a2aade9f5e55ffce2d14a1b`); the prior
  `index-BAUIMHQa.js` is no longer referenced. 99 `/api/*` paths and 42 route paths
  are unchanged. New paths: MFA `{type}/{id}/verify`, `{type}/{id}/send`,
  `push/{id}/poll-setup`, `push/poll-login`, `webauthn/options|login`, `2fa/reset`,
  and `chat/messaging/jwt`.
- Sink review: no new app-level `dangerouslySetInnerHTML`, `.innerHTML`, or redirect
  sink. Release-notes blocks (remote, vendor-authored) and static i18n menu text are
  the only app HTML sinks; `postMessage` still validates `.ui.com` and uses the current
  origin for the MSP setup result.
- Site Manager build (`main-0..7`, e.g. `main-0` sha256 `43393b8a...b9209`):
  `account-bridge` origin check `.endsWith(".ui.com")`; `navigation.requested` requires
  `host === "unifi"` and a single-slash path; no new sink.

### New endpoint results
- Pre-MFA `POST /mfa/email/{id}/send` -> `204` (own), `POST .../verify` -> `401`;
  L1 own email verify -> `400` requiring `oneTimePassword`; L1 `POST /2fa/backup` ->
  `499 L2_REQUIRED` (L2 -> `201` new codes).
- L2 cross-account B email/TOTP `verify`, `send`, `DELETE` -> `404`; `PATCH` -> `405`;
  `/2fa/reset` -> `404`; push poll-login -> `400 Invalid session`; poll-setup for an
  unknown id -> `404`.
- `POST /chat/messaging/jwt` -> session-bound JWT; body `email`/`external_id`/`user_id`
  ignored; unauth -> `401`.
- Cloudaccess `hosts`, `sites`, `archived-backups`, `invitations`, `colocated-hosts`
  -> `200` empty for A; enterprise organizations empty; no IDs to test for IDOR.
- Password-reset host-header poisoning blocked: the reset request requires
  reCAPTCHA plus vendor anti-bot fields; score token -> `403
  CHALLENGE_RECAPTCHA_TOKEN_REQUIRED`, no challenge solved. Zendesk search stayed
  captcha-gated (`x-captcha-token`), and a fresh B ticket was unavailable (`429`).

## Session 15 (2026-11-17T20:46Z)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Bundle refresh
- `www.ui.com` main bundle changed to `/microsite/static/index-BfxHSOgp.js`
  (934,244 B, sha256 `0722ab3b72947505fffdf3b406b68d957e204215c00a26489eba112c8eae58f9`);
  187 chunk refs, 156 + 99 chunks downloaded/audited. `account.ui.com` bundle
  unchanged (`index-CYDY7PBp.js`).
- www sinks: all `dangerouslySetInnerHTML` sites render i18n/static data;
  `DownloadStarted` `link` param requires https + allowlisted
  `dl.ubnt.com`/`dl.ui.com`/`fw-download.ubnt.com` and is rejected otherwise;
  `Landing` hash only toggles `#partners`. No DOM XSS/open redirect.
- Account: `iS`/`sS` redirect validators reject external, `javascript:`, `//`,
  and backslash targets; `?org=` is billing-only (out of scope).

### New endpoint results
- `POST https://sso.ui.com/api/sso/v1/user/self/zendesk_user` -> `200` empty;
  body `external_id`/`email`/`role` ignored.
- `resendVerificationEmail` (`/api/sso/v1/verify`) has no call site; POST
  `/api/sso/v1/verify/email/<A>` -> `405`.
- `POST https://account.svc.ui.com/zendesk/ticket` -> `400 BAD_REQUEST`
  (input/captcha gate); follow-up -> `429 RATE_LIMITED`; no mass-assignment result.
- `account.svc /zendesk/user` body fields (`external_id`/`email`/`role`/`id`)
  remain ignored; no persistence.

### Status
- 45 routes = 37 account-ui + 8 www/unifi/activate; 30 done / 15 blocked.
- Unresolved unchanged: credentialed CORS (needs attacker-controlled `*.ui.com`),
  invite `?role=` (no pending invitation), billing/MSP/passkey blockers.

## Session 16 — 2026-11-18T20:21Z (continuation)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Bundle refresh
- `account.ui.com` `index-CYDY7PBp.js` unchanged (sha256 `14c9788e...2d14a1b`);
  `www.ui.com` `index-BfxHSOgp.js` unchanged (`0722ab3b...eae58f9`).
- Site Manager new build `main-0.2678141fb293ea0d.js` (`5bccf419...3993a1b`) plus
  `main-7.89817c7552da11f1.js` (`c9b7ad08...c61083`). Re-audit: account-bridge
  origin `.endsWith(".ui.com")` with reporter/version/Zod checks; uid portal host
  constrained to `${domain}${fixedSuffix}`; `?link=` stored only; `appview` boolean;
  debug params enum/regex validated. One release-notes `dangerouslySetInnerHTML`
  (vendor-authored), no `innerHTML`/`eval`/`srcdoc`.

### New endpoint results
- `GET /api/sso/v1/user/self/roles` 200 for A and B with a fixed beta role list;
  `POST` -> `405 METHOD_NOT_ALLOWED`. Roles are not client-writable here.
- `POST /api/sso/v1/address/validator` is **unauthenticated**: valid US address ->
  `204`; missing country -> `400 country required`; invalid country / >10-char
  postal code -> `400`. OPTIONS reflects any `https://*.ui.com` Origin with
  credentials (known CORS class). No object access or injection.
- `POST /api/sso/v2/user/self/mfa/email/{id}/send`: own 200 (`otp_prefix`),
  cross-account B id -> `404`, unauth -> `401`.
- Mass assignment `PUT /api/sso/v1/user/self`: `scopes`, `account_type`,
  `is_staff`, `groups`, `mfa_required`, `is_superadmin` -> `204` but not persisted;
  `session_ttl_seconds` -> `499 L2_REQUIRED`. `429` rate limits observed.

### Status
- 45 routes = 37 account-ui + 8 www/unifi/activate; 30 done / 15 blocked (unchanged).
- Evidence: `result/server-side/account.ui.com/session16-ledger.md`,
  `result/server-side/account.ui.com/traffic/session16-*.txt`.
- No Discord notification sent (notification bar not met).

## Session 17 — 2026-11-19T07:03Z (continuation)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Bundle refresh
- `account.ui.com` `index-CYDY7PBp.js` unchanged (sha256 `14c9788e...2d14a1b`);
  `www.ui.com` `index-BfxHSOgp.js` unchanged (`0722ab3b...eae58f9`);
  `activate.ui.com` `index-1CNh1WqS.js` (`7ebf64bb...7dcd90`). No new code to diff.

### New endpoint results (chat/passwordless)
- `POST /api/sso/v1/passwordless/options` now returns 200 WebAuthn
  `publicKeyCredentialRequestOptions` (`rpId ui.com`, `allowCredentials: []`) for a
  test email; unknown users fall into the same shared 429, so no existence oracle.
- `POST /api/sso/v1/passwordless/login` validates the credential payload
  (`400 Invalid credential payload` on `{}`/fake structs); schema-valid attempts hit
  `429 RATE_LIMITED`. No bypass; no passkey registered.
- `GET /zendesk/tickets/ccd` -> empty for A/B. `/zendesk/comments?ticket_id=` -> 404
  (path form remains owner-checked 403 cross-account).
- **`/chat/queue` (new coverage):** `POST {userId,department}` -> 201, `GET` -> own
  `queueInfo`, `DELETE` -> 204. The body `userId` is optional and ignored: posting B's
  uuid as A still leaves B not queued, `X-User-Id` is ignored, and the subsequent
  `chat/messaging/jwt` is still A's (`external_id` = A). Queue/JWT are session-bound.
  `OPTIONS` with `Origin: https://evil.ui.com` -> 403 (account.svc CORS strict).
  **Not Vulnerable.**
- Observation (not a finding): arbitrary `department` is stored in the queue and
  echoed by `GET`; only rendered as `textContent` client-side and the agent side is
  third-party. Support-file helper `POST cloudaccess /devices/{consoleID}/support-files`
  IDOR is **Unresolved** (test accounts have no console/device IDs; enumeration
  prohibited).

### Status
- 45 routes = 37 account-ui + 8 www/unifi/activate; 30 done / 15 blocked (unchanged).
- Unresolved unchanged: credentialed CORS (needs attacker-controlled `*.ui.com`),
  invite `?role=`, billing/MSP/passkey blockers; new support-files IDOR blocker.
- Evidence: `result/server-side/account.ui.com/session17-ledger.md`,
  `result/server-side/account.ui.com/traffic/session17-chat-queue.txt`.
- No Discord notification sent (notification bar not met).

## Session 18 — 2026-11-20T07:12Z (continuation)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Bundle refresh
- `account.ui.com` rotated to `index-DUlTrD1u.js` (6,941,256 B, sha256
  `a26e5447...b680f5c`); old `index-CYDY7PBp.js` and `index-BAUIMHQa.js` still
  served. Diff: 98 API paths and 42 route paths identical; sink counts unchanged
  (dangerouslySetInnerHTML 18, .innerHTML= 16, eval 0, new Function 0,
  document.write 0). Build/dependency refresh only.
- `www.ui.com`, Site Manager, and `activate.ui.com` bundles unchanged.

### Client-side route gap
- `/subscribe` exists in the route config but was missing from the inventory. Its
  component reads `?product=` and redirects only to fixed internal subscription
  paths; no external/`javascript:`/attacker-controlled target. Added as the 38th
  account-ui route. Report: `result/client-side/account.ui.com/subscribe/report.md`.

### New endpoint results
- Legacy change-email `PUT /api/sso/v1/legacy/user/self/email` remains `403
  AUTHENTICATION_FAILED` (normal session); `account.ui.com` edge rejects PUT.
- `GET /api/sso/v1/legacy/user/self/email` -> `403` (matches prior).
- All-scope tally: 46 routes = 38 account-ui + 8 www/unifi/activate; 31 done /
  15 blocked.

### Status
- Evidence: `result/server-side/account.ui.com/session18-ledger.md`,
  `result/server-side/account.ui.com/traffic/session18-*.txt`.
- No Discord notification sent (notification bar not met).

## Session 19 — 2026-11-20T07:30Z (continuation)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Bundle / validator re-check
- `index-DUlTrD1u.js` unchanged from Session 18; no new code.
- Re-verified the redirect host allowlist (`NS()`): last two hostname labels must
  be exactly `ui.com`/`ubnt.com`/`uisp.com` over http(s); `evilui.com`,
  `ui.com.evil.com`, and `account.ui.com.evil.com` are rejected. No open redirect.

### Account chooser / MFA / reset
- Fresh A login with `remember_me:true` (mobile UA) -> `499` 2FA -> OTP read from
  Maildrop GraphQL (`POST https://api.maildrop.cc/graphql`) -> `/login/2fa` `200`,
  new `UBIC_AUTH`; `/user/self` `200`.
- `GET /account-chooser` is driven by the HttpOnly `ACCOUNT_CHOOSER` cookie
  (Domain `sso.ui.com`, SameSite=Strict); returns only the caller's own saved
  entry (email/username/picture_url/opaque_id/remembered_at).
- `DELETE /account-chooser/{opaque_id}` -> `204` for random, own, and another
  account's id. Clean cross-account test: B deleting A's opaque_id did **not**
  remove A's entry. Cookie-scoped/idempotent, **not an IDOR**.
- `/user/self/2fa`: OPTIONS allows GET/POST only; GET and POST `{}` -> `409
  MFA_ALREADY_ENABLED` (no state change); `/mfa/totp` at L1 -> `499 L2_REQUIRED`.
  No L1 MFA-disable/reset primitive.
- `POST /api/sso/v1/password/{user}`: `{}` -> `400 VALIDATION_ERROR` (missing
  `_ubiquiti_private_key`, `captcha`, `apple_devicecheck_token`); dummy values ->
  `403 PERMISSION_DENIED`; no email sent, so reset-link host-header injection
  remains Blocked.

### Status
- 46 routes = 38 account-ui + 8 www/unifi/activate; 31 done / 15 blocked.
- Inventory updated: `/subscribe` route, current bundle entry, and Session 19
  endpoint observations added to `result/testing-inventory.json`.
- Evidence: `result/server-side/account.ui.com/session19-ledger.md`,
  `result/server-side/account.ui.com/traffic/session19-account-chooser-2fa-reset.txt`.
- No Discord notification sent (notification bar not met).

## Session 21 — 2026-11-20T20:15Z (continuation)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### www.ui.com Next.js/Turbopack rebuild (new attack surface)
- App Router route table recovered from `03lc1g5u1-quw.js`; dynamic routes
  `/download/[productFamily]` and `/download/software/[slug]`.
- Unknown dynamic params -> 404, but value is percent-encoded in the RSC flight
  payload and `canonical`/`og:url`; raw `"`, `<`, `>`, `</script>` do not break out.
- `/download/unifi` -> 200; data fetched from `download.svc` `/v2/downloads`
  (out of scope). `download-started` link builder uses server `fileUrl`.
- `?link=` allowlist re-confirmed in new chunk `3h4qiliw__8ql.js`: `u()` = https +
  hostname ∈ {dl.ubnt.com, dl.ui.com, fw-download.ubnt.com}; userinfo/suffix/`//`
  bypasses rejected and absent from HTML. `dangerouslySetInnerHTML` = static translations.
- CVE-2025-29927 `x-middleware-subrequest` payloads ineffective (`x-middleware-rewrite:
  /us/en` still present). `//host`/`%2f%2f`/`?redirect=` -> 404/inert.
- No Server Actions (0 ids); `/_next/image` and source maps 404; newsletter -> Mailchimp
  (out of scope); `/wafflejs` exposes django-waffle flags only (low info).

### Status
- No route-status change; 47 routes = 38 account-ui + 9 www/unifi/activate (32 done / 15 blocked).
- Inventory: added `www.ui.com` Next.js rebuild section to `result/inventory/routes.md`.
- Evidence: downloaded chunks under `/tmp/www20/` (session-local, not committed).
- No Discord notification sent (notification bar not met).

## Session 22 — 2026-11-21T19:14Z (continuation)
No new confirmed high-impact vulnerability. `confirmed-vuln.txt` unchanged.

### Builds unchanged
- `account.ui.com` still `index-DUlTrD1u.js` sha256 `a26e5447...b680f5c`
  (same as Sessions 18–21). Site Manager `main-0.2678141f`/`main-7.89817c75`
  and `www.ui.com` Next.js `dpl=ebfbbf36...` unchanged (Sessions 16/21).
  No new code to diff; focused on untested hypotheses instead.

### Fresh authenticated session
- Account A login reproduced end-to-end via Maildrop GraphQL OTP:
  `POST /api/sso/v1/login` -> `499 {"required":"2fa"}` + `UBIC_2FA`;
  `POST /api/sso/v1/login/2fa {token}` -> `200` + `UBIC_AUTH`
  (uuid `d8946fad-2b8e-4cf0-82c5-5d955b57b829`, username `testttt12`).

### Mass assignment / prototype pollution (negative)
- `PUT /api/sso/v1/user/self {"twofa_enabled":false}` -> `204`, re-read still `true`.
- `PUT` `{"is_verified":false,"email_verified":false}` -> `204`, re-read still `true`.
- `PUT` `{"__proto__":{"is_admin":true,...}}` / `{"constructor":{"prototype":...}}`
  / nested `__proto__` -> `204` or `429`; re-read `is_admin`/`polluted` null.
- `PATCH /user/self/settings {"__proto__":{...}}` -> `200`, no persisted effect.
- Not vulnerable to these classes.

### Credentialed CORS re-verified (still unresolved, not weaponizable)
- `GET sso.ui.com/api/sso/v1/user/self` with A cookie reflects
  `ACAO: https://evil.ui.com|https://ui.com|https://a.b.ui.com` +
  `ACAC: true`; rejects `http://`, `evilui.com`, `ui.com.evil.com`,
  trailing-dot, `:8443`, `null`, `notui.com`. Primitive confirmed; still needs
  an attacker-controlled `*.ui.com` origin.

### `*.ui.com` CNAME / takeover survey (negative)
- 21 non-`svc` hosts from bundles: `ir.ui.com`->investis.com,
  `secure-uploads.ui.com`->`*.ss-domain.com` (SendSafely, live Google SSO
  `hd=ui.com`), `status.ui.com`->Statuspage (`stspg-customer.com`),
  `unifi.dev/stg.ui.com`->CloudFront (403), `unifi.df.ui.com` no record.
  No dangling/claimable target -> no attacker-controlled origin found.

### Upload / legacy sink checks (negative for impact)
- Picture upload rejects `image/svg+xml` (`415 not a supported image format`);
  stored file re-encoded to 40x40 `image/png`, `immutable` -> no upload XSS.
- Legacy `www.ui.com` `main.min.js` `constructUserPopup()` injects
  `picture` via `.html('<img src="'+picture+'">')` and `first_name`/`last_name`/
  `email` via jQuery `.append()` from `/user/self`. Self-XSS only (renders the
  caller's own data); no cross-user render found. Excluded per self-XSS rule.
- `/contact/?q=` reflected only percent-encoded in `og:url` and inline
  `$.fn.globals.set("url",{absolute:"..."})`; `"`,`<`,`</script>` do not break out.
- Site Manager bundles: only app-level `dangerouslySetInnerHTML` is Release Notes
  (prior-known); no sink for account names/pictures.

### Status
- No route-status change; 47 routes = 38 account-ui + 9 www/unifi/activate
  (32 done / 15 blocked).
- Evidence under `/tmp/s22/` (session-local, not committed).
- No Discord notification sent (notification bar not met).

## Session 23 (2026-11-22) — endpoint re-verification (no route-status change)
- Re-ran client-side redirect/sink review on current `index-DUlTrD1u.js`:
  `xQ`/`TQ`+`NS`/`IS` and `/switch` are validated; no open redirect.
- Re-tested registration captcha (score key -> challenge; account_backend ->
  invalid captcha) and classified reCAPTCHA keys (valid site keys: account_backend,
  feedback, score; invalid: high_risk, medium_risk, challenge).
- cloudaccess STS creds issued but role is tightly scoped; all A tenant resources
  empty; random device lookup -> 404.
- Zendesk `search_tickets` caller gated off (`allowBillingSearch:false`); B
  pre-MFA email MFA send requires a session -> both remain Blocked.
- Ledger: `result/server-side/account.ui.com/session23-ledger.md`.
- Status: 47 routes = 38 account-ui + 9 www/unifi/activate (32 done / 15 blocked).

## Session 24 (2026-11-23) — B session recovered; unauth avatar endpoint (excluded)
- Recovered and validated Account B full-session `UBIC_AUTH` from `result/logs/opencode.log`
  (`UUID=7c5aab2b-...`, exp `1797401599`, L2) → `/user/self` `200`. Minted fresh B
  pre-MFA `UBIC_2FA` via password step; B MFA is email OTP to B's maildrop
  (authenticator `a646df96-...`). Completed a fresh A email-OTP login end-to-end.
- Confirmed `GET /api/sso/v1/user/{uuid}/picture` unauthenticated (avatar URL, `404`
  unknown uuid). Sibling routes/writes/roles properly protected. **Excluded** from
  `confirmed-vuln.txt` (low: public CDN avatar + UUID existence oracle).
  Report: `result/findings/VULN-20261123-001/`.
- Negative: MFA email-send session-scoped; `/login/2fa` code session-bound; pre-MFA token
  rejected on sensitive endpoints; Zendesk comment read/write IDOR blocked (ownership +
  reCAPTCHA); header impersonation ignored; login redirect validator robust.
- `POST /user/{uuid}/roles/beta` uuid-scoped (`A→B 403`, `B own 204`). `www.ui.com`
  `/search/autocomplete/` now `302 → /`.
- Status: 47 routes = 38 account-ui + 9 www/unifi/activate (32 done / 15 blocked). B
  session now available for future cross-account tests. No Discord notification.

## Session 25 (2026-11-23) — new sso endpoint + address BOLA re-test (no route-status change)
- Builds unchanged (account `index-DUlTrD1u.js` sha256 `a26e5447...`; www dpl `ebfbbf36...`).
  Recovered/validated A + B sessions (`/user/self` `200`).
- NEW endpoint `GET /api/sso/v1/zendesk_login` (not in SPA config): unauth → `302`
  `account.ui.com/login`; auth → `302 ubnt.zendesk.com/access/jwt?jwt=<name/email/external_id>`.
  `return_to` forwarded by sso but Zendesk normalizes it to `help.ui.com/hc` → no open
  redirect. CORS reflects `*.ui.com` + `ACAC:true` on the `302`, but the JWT lives only in
  `Location` (opaque on `redirect:'manual'`, no CORS on follow) → **Not Vulnerable**.
- Negative: no JSONP (`callback`/`format`/`Accept: application/javascript` → `406`/`404`);
  `shopify_login` fixed redirect; path-form `PUT/DELETE /user/{uuid}/address/{id}` → `404`;
  cross-uuid `POST /user/{B}/address` → `403`; body `user` override ignored (creates for
  self); B modifying A's address → `404`. Disposable test addresses cleaned up (`204`).
- Recon: 94 `ui.com` hosts resolved; no dangling CNAME. `blog/community/design/mobility/help`
  are not in the approved component list → observed only, recorded in `out-of-scope.txt`.
- www.ui.com hostile cookie / `X-Forwarded-Host` / `X-Forwarded-Proto` / `//` path probes
  inert (`200`, `x-middleware-rewrite:/us/en`, cookies reset; `//` → `404`). No poisoning.
- Status: 47 routes unchanged (32 done / 15 blocked). No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session25-ledger.md`.

## Session 26 (2026-11-23T23:44Z) — new coverage, no route-status change
- Builds unchanged: account `index-DUlTrD1u.js` sha256 `a26e5447...`; Site Manager
  `main-0.2678141...`/`main-7.89817...` (Session 16); www Next.js unchanged.
- Recovered/validated A+B sessions; A escalated to L2 (password) for email-flow tests.
- New negatives: `POST /api/sso/v1/password-strength` (v1) is zxcvbn-only; v2 returns policy
  requirements; no reflection. `email/verify/send` rejects CRLF (parse + email validation),
  uniqueness is case-insensitive; no header injection / ATO. A's email unchanged.
- Bounded GET-only SSO discovery (20 candidate paths) -> all `404`; no hidden endpoints.
- www Next: no `/_next/image`; `/api/*` 301 -> `store.ui.com` (out of scope).
- Runtime (Chrome MCP): `login?redirect=https://evil.com|//evil.com|javascript:alert(1)`
  do NOT redirect/execute; `www.ui.com/download/unifi` renders normally.
- Client-side `account-frame`/postMessage bridge re-analysed: `Rw()` posts PII only to
  `kw()`-validated parent (https + ui.com/ubnt.com/uisp.com); `Gge()='*'` only in non-prod;
  inbound Megaphone requires `source===parent` + `kw(origin)`; popup result uses self
  targetOrigin. Not Vulnerable (documents a previously unsummarised mechanism).
- Site Manager unaudited chunks: BroadcastChannel user-sync is same-origin; invite role
  forward is existing VULN-20261114-001 (still Unresolved, no invitation); SW fetch proxy is
  SW-scoped. No new exploit.
- Status: 47 routes unchanged (32 done / 15 blocked). No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session26-ledger.md`;
  evidence `result/server-side/account.ui.com/traffic/session26-newcover.txt`.

## Session 27 (2026-11-24T09:37Z) — www redeploy audit + device-token endpoints, no status change
- Builds: `www.ui.com` redeployed `dpl=6f710854cbbfd59f08058493f6937313e2161848`
  (was `ebfbbf36…`), Next.js `16.4.6` + Turbopack (patched; >=16.2.11/16.4.5).
  `account.ui.com` `index-DUlTrD1u.js` sha256 `a26e5447…` and Site Manager `main-0.2678141…`
  unchanged.
- www chunk audit (36 initial + 6 lazy): `dangerouslySetInnerHTML` static/i18n only; only
  query param consumed is `appview` (no sink); no usable Server Actions; `/download/software/<slug>`
  percent-encoded into RSC payload; link `u` allowlist strict (`https:` + hostname ∈
  dl.ubnt.com/dl.ui.com/fw-download.ubnt.com). Clean.
- New negatives: `token/setup`+`token/login` require `token` (400); random tokens -> generic
  `404` with no rate-limit headers and no valid-vs-invalid oracle; unauth -> `401`.
  `PUT /user/self {username}` -> `499 L2_REQUIRED` (fresh password re-auth needed, not a finding).
  Cache-deception suffixes -> `404` / `cache-control: private, no-cache`, `vary: Cookie`.
  www XFH/X-Host/Forwarded poisoning inert (`x-nextjs-cache: HIT`, `og:url` fixed); no
  open-redirect on `?s/?l/?redirect/?next/?link`; wildcard 302 reflects only real `*.ui.com` Host.
- CORS primitive still un-weaponizable (no attacker-controlled `*.ui.com` origin).
- Status: 47 routes unchanged (32 done / 15 blocked). No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session27-ledger.md`;
  evidence `result/server-side/account.ui.com/traffic/session27-www-sso-account.txt`.

## Session 28 (2026-11-25T08:10Z) — new builds audited; new www route + device endpoint
- Build deltas: `account.ui.com` `index-YVfMK5j0.js` (sha256 `5cb23f64…`, 6,961,507 B;
  dependency bump only — 99 API paths/sinks/redirect-validator identical to
  `index-DUlTrD1u.js`); `www.ui.com` redeployed `dpl=cf2ef489…`.
- New www route tested: `/identity/qrcode/desktop/bt_pairing` (static marketing page,
  no reflected source/sink; unknown subpaths -> `/endpoint`). Download `link` allowlist
  unchanged. Client-side: Clean.
- New endpoint tested: `GET/POST /api/sso/v1/user/self/device` -> 404 / `400
  DEVICE_ID_REQUIRED` then `DEVICE_INFO_NOT_FOUND`; unauth 403; self-scoped.
  Server-side: Not Vulnerable.
- Passive DNS recon (50 hosts): all AWS/CloudFront/JFrog-owned; no dangling CNAME, so the
  credentialed-CORS primitive remains blocked. New non-approved hosts recorded in
  `out-of-scope.txt` (not tested).
- Status: **48 routes = 38 account-ui + 10 www/unifi/activate (33 done / 15 blocked)**.
- No new high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session28-ledger.md`;
  new-route report: `result/client-side/www.ui.com/identity-qrcode-desktop-bt_pairing/route-report.md`.

## Session 29 (2026-11-25T08:52Z) — builds unchanged; discovery/authz/type-juggling (no status change)
- Builds identical to Session 28: `account.ui.com` `index-YVfMK5j0.js` sha256
  `5cb23f64…`; `www.ui.com` `dpl=cf2ef489…`. No new JS/route to diff.
- **New discovery:** `GET https://sso.ui.com/.well-known/openid-configuration` (`200`)
  is minimal (issuer + jwks_uri + RS256 id_token + sub/iss/exp); no authorize/token/
  userinfo endpoints (`/oauth/*`, `/saml/metadata` -> `404`). No OAuth flow to attack.
- **New negative (authz):** all MSP IdP backend endpoints (`fabric.svc.ui.com`
  `idp`, `idp/configuration`, `idp/credentials`, `idp/scim-token`, `idp/sync-targets`,
  `idp/sync-jobs/1`, `/v2/idp/directory/groups`) -> `403 no_msp_membership`; unauth `401`.
  No secret leak.
- **New negative (captcha/injection):** Zendesk `search_tickets`/`search_ccd` enforce
  reCAPTCHA before query; `/zendesk/tickets?requester_id=` -> `404`. Login/OTP/level
  endpoints strictly reject non-string JSON (`$ne`/`$gt`/array/bool -> `400`); wrong
  password on `login/level` -> `403`, level stays 1; `level/refresh` L1 -> `499`.
- **Runtime (Chrome MCP):** login page renders; `login?redirect=javascript:alert(...)`
  does not navigate/execute.
- **Recon:** CT `%.ui.com` (1,569 names) — no dangling/takeover-prone CNAME;
  `dev-store.ui.com` is a live password-protected Shopify store; still no
  attacker-controlled `*.ui.com` origin (CORS stays blocked).
- Status: **48 routes unchanged (33 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session29-ledger.md`;
  evidence `result/server-side/account.ui.com/traffic/session29-discovery-authz.txt`.

## Session 30 (2026-11-26T07:57Z) — new builds; new CyberSecure route, no status change on old routes
- Build deltas: `account.ui.com` rotated to `assets/index-CGj0vhTX.js` (7,278,468 B,
  sha256 `970b5e85…7375`; +317 KB, adds CyberSecure feature); `www.ui.com` redeployed
  `dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60`; `unifi.ui.com` new Site Manager bundles
  + new `chunk-resolve-legacy-pseudonym-sweep`.
- **New account route tested:** `/subscriptions/cyber-secure/subscribe`
  (`gateway_hardware_id`/`host_id`/`org`/`open`/`payment_intent`). Unauth → `302` login
  `innerRedirect` (encoded); auth A → "Gateway not available". No app DOM reflection/sink;
  only third-party Stripe iframe `#url`. Client-side **Not Vulnerable**. Sensitive calls
  (`ips.svc`, `enterprise.svc`, `billing.svc`) are out of scope.
- **New in-scope endpoint:** `GET cloudaccess.svc /api/v1/sites?includeStatistics=true` →
  `200 {"data":[]}` (A has no sites); unauth/no-SigV4 → `403 Missing Authentication Token`.
  **Not Vulnerable.**
- **New unifi routes** (`/iam/roles`, `/iam/all-sites`, `/iam/roles/:roleId`, `/iam/roles/new`,
  `/msp`, `/msp/customers`, `/msp/team`, `/account/info`, `/orgsettings`,
  `/consoles/:hostId/devices`) render empty Site Manager state (no org/MSP); API 403.
  Bundle API path set unchanged (239); new pseudonym-sweep chunk has no user input.
- **www new deploy:** `?link=` on `/download/unifi/download-started` still stripped/ignored
  (no redirect, no evil href); no new query source/sink in 36 initial chunks.
- Status: **53 routes (38 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session30-ledger.md`;
  client route report: `result/client-side/account.ui.com/subscriptions-cyber-secure-subscribe/route-report.md`;
  evidence: `result/server-side/account.ui.com/traffic/session30-cybersecure-delta.txt`.

## Session 31 (2026-11-26) — no route-status change beyond 3 new www routes
- Builds unchanged vs Session 30; fresh sink audit of current Site Manager build found no
  URL-reachable DOM XSS (single `dangerouslySetInnerHTML` = Zod-validated release notes).
- Added 3 in-scope www routes as done: `/ccpa-request/`, `/gdpr-request/`,
  `/global-request/` (static OneTrust-iframe wrappers, no app sink).
- Ledger: 57 routes (42 done / 15 blocked). No new high-impact finding; confirmed-vuln.txt unchanged.

## Session 32 (2026-11-27T08:08Z) — untested in-scope endpoints, all negative
- Builds unchanged vs Session 31 (account `970b5e85…`; Site Manager `main-0.b06362b8…`;
  www `dpl=e1f4c3c3…`).
- Diffed 105 bundle API paths vs inventory; found one untested in-scope endpoint:
  `GET account.svc /zendesk/tickets/closed`.
- Zendesk closed tickets: A/B scoped to own tickets; `requester_id`/`user`/`page` ignored;
  unauth 401. Not Vulnerable.
- A re-escalated to L2. Cross-account `DELETE` session/trusted-device/MFA -> 404; cross-account
  picture POST/DELETE -> 403 mismatching UUID. No IDOR/BAC.
- SSO POST verify/search/password -> 404 on sso.ui.com (bundle base sso.ubnt.com, out of scope);
  registration still captcha-gated.
- Passkey/WebAuthn: registration L2-gated (L1 -> 499); L2 creates only a pending key, not
  usable for login (options 404). No MFA bypass; test key deleted.
- Status: **57 routes unchanged (42 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session32-ledger.md`;
  evidence: `result/server-side/account.ui.com/traffic/session32-*.txt`.

## Session 33 (2026-11-27T21:00Z) — minifier-only build; untested in-scope endpoints negative
- Build delta: account `index-D7cQ-F1j.js` (sha256 `f75b4c9c…303a`) vs `index-CGj0vhTX.js`
  (`970b5e85…`). 116 API path literals and sink counts identical; only minifier variable
  renames → no new surface. Site Manager (`main-0.b06362b8…`/`main-7.8d401a…`) and www
  (`dpl=e1f4c3c3…`) unchanged.
- Fresh A email-OTP login. **`POST account.svc /chat/messaging/jwt`** (new): mints a
  session-derived HS256 chat JWT; every body/query/header identity override ignored; pre-MFA/
  none 401; GET 404. Not Vulnerable.
- **`GET/POST account.svc /zendesk/user`** (POST new): self-scoped create-or-fetch; body
  `name`/`email`(=B)/`external_id`(=B)/`role:admin` ignored. Not Vulnerable.
- Negatives: `/zendesk/tickets/ccd` empty; `/zendesk/search_*` GET 404 (POST/captcha-gated);
  sso `/account-chooser` empty (auth+unauth); sso `/geo` 404; cloudaccess
  `/devices/{id}/application-devices` 403 (SigV4/STS, no devices). Site Manager same-origin
  `/api/...` paths are SPA fallback; real bases are out-of-scope `*.svc` / console proxies.
- Status: **57 routes unchanged (42 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session33-ledger.md`;
  evidence: `result/server-side/account.ui.com/traffic/session33-newtests.txt`.

## Session 34 (2026-11-28T07:30Z) — continuation; www new deploy, fresh A/B sessions
- Build deltas: `account.ui.com` unchanged `index-D7cQ-F1j.js` (sha256
  `f75b4c9c...303a`, same as S33). `www.ui.com` REDEPLOYED
  `dpl=d6fbc335af54cb2739a6c9ebd9f765dc52426e14` (was `e1f4c3c3...`).
  `activate.ui.com` unchanged `index-1CNh1WqS.js`.
- www new deploy: 36 initial chunks audited. Sinks: 28 `dangerouslySetInnerHTML`
  (React/Next internals + static i18n; app uses same `02aqcd17vx73t.js` route
  allowlist), 7 `.innerHTML=` (React/GTM/SendSafely internals). Only query params
  consumed are `appview` + Next RSC internals; no new URL source→sink. Download
  `?link=` allowlist chunk `3qz-ufud26idy.js` unchanged (https + dl.ubnt.com/
  dl.ui.com/fw-download.ubnt.com). Client-side: Not Vulnerable.
- Fresh Account A + Account B sessions established end-to-end (password -> email
  OTP via Maildrop GraphQL -> `/login/2fa` 200 -> `UBIC_AUTH`); `/user/self` 200 for
  both. (Tokens not copied into files.)
- Site Manager (`unifi.ui.com`) bundles unchanged vs S31–S33 (`main-0.b06362b8…`,
  `main-7.8d401a…`, runtime `393f084b…`).
- Runtime (Chrome MCP) download `?link=` allowlist on new deploy rejects external
  (`https://evil.com`), userinfo (`https://dl.ui.com@evil.com`), and `javascript:`
  values (query stripped, no `evil.com` anchor/iframe). 404/slug paths not reflected;
  `_next/image`/`_next/data`/`/api/` 404; no real Server Actions (single
  `createServerReference` = RSC runtime definition, no action IDs).
- `sso /zendesk_login?return_to=<x>`: sso forwards `return_to` verbatim, but Zendesk
  normalizes the hop to `help.ui.com/access/return_to?...&return_to=https://help.ui.com/hc`
  (302); single-use JWT not exposed to attacker. No open redirect. `jwt/token`,
  `shopify_login`, `logout`, `account /login?redirect=` all fixed/no-redirect.
- Zendesk create mass-assignment variants (`requester_id`=B, `organization_id`,
  `assignee_id`, `status`, `priority`, `collaborators`) -> `400 BAD_REQUEST`;
  create quota `x-ratelimit-limit: 1` exhausted (reset ~2026-11-28T08:46Z). No ticket
  created/persisted. **Unresolved (rate-limited)**, not a finding.
- `PUT sso /user/self {"picture":"https://example.com/s34.png"}` -> 204 but `picture`
  unchanged (server-managed). `{"first_name":"<img ...>"}` -> `429`, unchanged;
  restored. No mass assignment.
- Status: **57 routes unchanged (42 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session34-ledger.md`.

## Session 35 (2026-11-28T19:53Z) — Zendesk mass-assignment resolved; trust-device flow negative
- Build check: `account.ui.com` unchanged `index-D7cQ-F1j.js` (sha256 `f75b4c9c…303a`);
  `www.ui.com` edge serves `dpl=e1f4c3c3…` (S33 deploy) with S34 chunk hashes → no new
  code; `activate.ui.com` unchanged. `unifi.ui.com`/`*.ui.com` now 302 to
  `account.ui.com/login?redirect=<requested URL>` (no open redirect).
- **Zendesk create mass-assignment RESOLVED (negative).** Found the correct body shape
  (`ticket_form_id`, `requester{email,name}`, `tags`, `subject`, `comment{body}`,
  `custom_fields`); the S34 `400` was a wrong body shape, not field rejection.
  `POST /zendesk/ticket` with `requester` = B's email → `201` but `requester_id` =
  **A (44644434942359)** — server binds requester to session. Ticket `6186219` closed
  (`PUT /zendesk/ticket/6186219/close` `200`). Not Vulnerable.
- **SSO trust-device flow tested (negative).** `GET /user/self/device` returns the
  current server-issued device (stable across UA); `POST /user/self/device` trusts it
  and adds a server-side-hashed entry to `/trusted_devices` (`device_name` ignored).
  Pre-MFA (`UBIC_2FA` only) → `403` on all device/trusted-device routes (no
  password-only trust / MFA bypass). `DELETE /trusted_devices?id=<hash>` `204` revokes
  the bound current session (`401 Session expired`) — self-only. Not Vulnerable.
- Status: **57 routes unchanged (42 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session35-ledger.md`.

## Session 36 (2026-11-29T07:00Z) — Zendesk html_body/collaborators hypothesis closed (negative)
- Build check: all builds unchanged (account `index-D7cQ-F1j.js` sha256 `f75b4c9c…303a`;
  www `dpl=e1f4c3c3…`; activate `index-1CNh1WqS.js`; unifi `main-0.b06362b8…`; wildcard
  `evil.ui.com` identical SPA). No new code.
- **Zendesk `comment.html_body` + `collaborators` stored-XSS — RESOLVED (Not Vulnerable).**
  Bundle create call site sends only `{ticket_form_id, requester, tags, subject,
  comment:{body}, custom_fields}`. A create with `html_body`+`collaborators` -> `400`
  (create quota 1 exhausted). Comment endpoint requires reCAPTCHA before schema/ownership.
  Decisive B create with `body`+`html_body`+`collaborators:[A]` -> `201` ticket `6186823`,
  but `description`=body, `collaborator_ids:[]`, and the stored `html_body` is the escaped
  plain body (`<b>`/`<img onerror>` dropped). A read -> `403`, A not a collaborator.
  Cleanup: `PUT /zendesk/ticket/6186823/close` -> `200`. The html-react-parser `html_body`
  sink is unreachable with attacker-controlled raw HTML; no cross-user delivery.
  Evidence: `result/server-side/account.ui.com/traffic/session36-htmlbody-collab.txt`.
- Other probes (negative): SSO `2fa/backup` `405`, `2fa` `409 MFA_ALREADY_ENABLED`, `mfa`
  `200` metadata, `settings` `200`, `picture` `200`, `OPTIONS 2fa/backup` `200`; Cloudaccess
  SigV4 `ucore/backups`/`archived-backups` empty (`/backup` 404, hosts/sites/devices empty);
  cross-account Zendesk ticket/comment/close `404`/`403`.
- Status: **57 routes unchanged (42 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session36-ledger.md`.

## Session 37 (2026-11-29T07:36Z) — builds unchanged; no new in-scope surface
- Build check: account `index-D7cQ-F1j.js` (sha256 `f75b4c9c…303a`), www `dpl=e1f4c3c3…`,
  activate `index-1CNh1WqS.js`, unifi `main-0.b06362b8…` — all unchanged since S33-S36.
- Fresh sink recount: 18 `dangerouslySetInnerHTML` / 23 `innerHTML` (library-internal
  only), 0 eval/Function/document.write/insertAdjacentHTML/srcdoc.
- 108 bundle API path literals diffed vs inventory: only out-of-scope `sso.ubnt.com`
  (`legal`, `idp/login-result`) and `ues.svc`/billing/enterprise/ips/storage/status
  paths are new. No new in-scope endpoint.
- Registration remains reCAPTCHA-gated (`POST sso.ui.com/api/sso/v2/users` +
  `CHALLENGE_RECAPTCHA_TOKEN_REQUIRED`); A/B test accounts used.
- Apex `ui.com` serves the www app; `/legal/*` 200, `/cyber-secure` 404, no reflection.
- No dangling CNAME on `static/rma/uisp/community/design/mobility.ui.com`
  (owned CloudFront/AWS), so the credentialed-CORS prerequisite is still unmet.
- Status: **57 routes unchanged (42 done / 15 blocked)**. No new high-impact finding;
  `confirmed-vuln.txt` unchanged; no Discord notification.
- Ledger: `result/server-side/account.ui.com/session37-ledger.md`.

## Session 38 (2026-11-29T20:21Z) — legacy www microsite + sso legal; builds unchanged
- Build check: account `index-D7cQ-F1j.js` sha256 `f75b4c9c…303a` (unchanged since
  S33); www `dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60` (unchanged); activate
  `index-1CNh1WqS.js` (unchanged); unifi -> 302 `account.ui.com/login?redirect=…`.
- New surface found via the live `www.ui.com/sitemap.xml`: legacy Django microsite
  pages (`/support/warranty/`, `/compliance/`, `/distributors/`, `/contact/`,
  `/newsletters/`) that render the full request URI into `og:url` and an inline
  `$.fn.globals.set("url", …)` script.
  - **Reflected query -> HTML/JS: Not Vulnerable.** The server percent-encodes the
    whole query (`"`->%22, `<`->%3C, `>`->%3E, `'`->%27, `;`->%3B, `&`->&amp;).
    Runtime Chrome check of `"><svg/onload=window.__xss=1>` -> `window.__xss=null`,
    0 `svg[onload]`, `og:url` literal encoded. No breakout.
  - Host-header injection -> CloudFront `403`; `X-Forwarded-Host` not reflected.
  - `content-cdn` legacy scripts (`plugins.min.js`/`main.min.js`) have only library
    `location.hash`/`location.href` uses; login link uses current page href.
- **`GET /api/sso/v1/legal`** (sso.ui.com, unauth) -> 200 static revision JSON;
  POST -> 405. Not Vulnerable.
- `/newsletters/` legacy Django: GET 200 (sets `csrftoken`), POST without CSRF -> 403.
- Open-redirect probes (`sso /logout`, `/legal`, `account /login`, `/switch`) -> no
  attacker-controlled `Location` / `javascript:` redirect. Not Vulnerable.
- `images.svc.ui.com/?u=` image proxy remains a `*.svc` host outside the approved
  component list (not tested; see `out-of-scope.txt`).
- Status: **57 routes unchanged (42 done / 15 blocked)** plus legacy www routes
  reclassified as done. No new high-impact finding; `confirmed-vuln.txt` unchanged;
  no Discord notification.
- Evidence: `result/client-side/www.ui.com/support-warranty/` and
  `result/server-side/www.ui.com/` (session38 ledger + traffic).

## Session 39 (2026-11-30T07:48Z) — builds unchanged; route/param completeness checks, no new finding
- Build check: `account.ui.com` `assets/index-D7cQ-F1j.js` sha256
  `f75b4c9c...303a` (same as S33-S38); `www.ui.com` `dpl=d6fbc335...` (same stable
  deploy); account last-modified 2026-11-27T16:41Z. No new code.
- Extracted the live SPA route table (backtick `path:` literals): **39 route paths**,
  all already present in `result/inventory/routes.md` — no undiscovered route.
- Bounded unauth endpoint discovery on `sso.ui.com` (52 path probes, one GET each,
  no fuzzing): only `/api/sso/v1/user` (DRF "Create User", `allow: POST, OPTIONS`)
  and `/api/sso/v1/user/self` (401) resolve; all others 404/405. `POST /api/sso/v1/user`
  is captcha/attestation-gated exactly like `/api/sso/v2/users` (`_ubiquiti_private_key`,
  `captcha`, `apple_devicecheck_token` required) -> no new registration path.
  No DRF API root exposed (`/api/`, `/api/sso/`, `/api/sso/v1/`, `/api/sso/v2/` -> 404).
- `POST /api/sso/v1/idp/login-result` state handling: `{}`, arbitrary, empty, and
  URL-like `state` all -> `400 STATE_MISSING` ("Login state missing or malformed").
  State is server-issued; no state-less/token-less login or `next` open redirect.
- `account.svc.ui.com` unauth sweep (17 paths): all `/zendesk/*` + `/chat/queue` 401,
  `/chat/messaging/jwt` 404, others 404, `/docs` 403. No unauthenticated data endpoint.
- Host-header / XFH reflection: `account.ui.com` XFH/X-Host/X-Forwarded-Server not
  reflected (S3 static, 0 markers); `sso.ui.com` spoofed `Host` -> CloudFront `403`,
  XFH not reflected. CORS unchanged (only `https://*.ui.com` reflected w/ credentials;
  `ui.com.evil.com`, `null`, `http://` rejected) — still needs attacker-controlled
  `*.ui.com` origin.
- www.ui.com live `sitemap.xml` = 82 URLs. Bounded reflected-parameter screen of all
  82 with `?ocs39="><svg/onload=...>` -> **0 raw reflections** (8 legacy Django pages
  percent-encode the marker; `/training/become-trainer` also encodes). Open-redirect
  probe of 9 dynamic routes with `redirect`/`next`/`url`/`return_to` -> no `Location`/
  meta-refresh to `evil.example`, no reflection.
- Status: **64 inventory routes unchanged (49 done / 15 blocked)**; no new high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session39-discovery.txt`,
  `session39-headers.txt`, `session39-idp.txt`, `session39-accountsvc.txt`,
  `result/client-side/www.ui.com/traffic/session39-sitemap-reflect.txt`,
  `session39-redirect-probe.txt`.

## Session 40 (2026-12-01T01:45Z) — builds unchanged; no new surface, no new finding
- Build check: `account.ui.com` `assets/index-D7cQ-F1j.js` sha256
  `f75b4c9c...303a` (same as S33-S39). `www.ui.com` new deploy id `dpl=b1fe294d...`
  but all 36 initial chunks byte-identical to the S34 manifest (0 changed, 0 new).
  Account bundle sink counts unchanged (23 innerHTML / 18 dangerouslySetInnerHTML /
  0 eval/Function/document.write/insertAdjacentHTML/srcdoc); only app-level parser is
  the escaped Zendesk `html_body`.
- Fresh A email-OTP login -> `UBIC_AUTH`; `/user/self` `200`.
- Re-verification (negative): CORS Origin matrix (only `https://*.ui.com` reflected
  with credentials; suffix/http/null/trailing-dot rejected); `account.svc` CORS strict
  `403`; `PATCH /user/self/settings` mass-assignment ignored (persisted
  `twofa_enabled:true`/`is_verified:true`); `/user/self/device` server-issued only.
- Status: **64 inventory routes unchanged (49 done / 15 blocked)**; no new high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session40-reverify.txt`,
  `result/server-side/account.ui.com/session40-ledger.md`,
  `result/client-side/www.ui.com/home/javascript/manifest-session40.md`.

## Session 41 (2026-12-02T01:59Z) — new account build (rebuild only); cookie/BFF tests negative
- Build check: `account.ui.com` rotated to `assets/index-D-5vDsy0.js` (sha256
  `0c2076d2...68ea`, 7,277,647 B; previous `index-D7cQ-F1j.js` `f75b4c9c...303a`).
  104 API path literals / 43 route path literals identical; sink counts identical
  (innerHTML 23, dangerouslySetInnerHTML 18, eval/Function/document.write/
  insertAdjacentHTML/srcdoc/outerHTML 0); literal diff = minifier renames only.
  `www.ui.com` new deploy id `dpl=82699111...` but 36/36 chunks byte-identical to
  S34. `activate.ui.com` unchanged. => no new code.
- Fresh A email-OTP login (password -> 499 -> maildrop OTP -> `/login/2fa` 200 ->
  `UBIC_AUTH`); `/user/self` 200.
- **ACCOUNT_CHOOSER cookie (new test):** opaque base64 `~20250930|blob|sig|sig|sig`;
  one-char tamper -> `400 Invalid cookie`; GET returns only A's own entry.
  Not Vulnerable.
- **Unauth `/user/{uuid}/<subresource>` sweep (61 names):** only `picture` 200
  (known excluded low); addresses/2fa/oauth/roles 401; 55 x 404. No new endpoint.
- **account.svc BFF bounded discovery (42 paths):** only known zendesk/chat paths
  resolve; `docs` 403; rest 404. `requester_id`/`user`/`email`/`external_id`
  query tamper on `/zendesk/tickets/closed` and `/zendesk/user` returns only A's
  own data (no BOLA). Not Vulnerable.
- CORS unchanged: sso reflects `https://evil.ui.com` w/ credentials, rejects
  `ui.com.evil.com`; account.svc strict 403. Credentialed-CORS remains blocked.
- Status: **64 inventory routes unchanged (49 done / 15 blocked)**; no new
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session41-*.txt`,
  `result/client-side/account.ui.com/login/javascript/manifest-session41.md`,
  `result/server-side/account.ui.com/session41-ledger.md`.
- **Additional S41 negatives:** BFF identity headers (`X-User-Id`, `X-Account-Id`,
  `X-Email`, `X-Forwarded-User`, `X-Remote-User`, `X-Zendesk-User-Id`,
  `X-Requester-Id` = B) ignored on `/zendesk/user` (still only A); account.svc
  CORS strict (only `https://account.ui.com`; evil/null -> `403 CORS_ERROR`);
  exact `/api/sso/v1/user/self/2fa/reset` -> 404 (dead config).

## Session 42 (2026-12-03T06:55Z) — www.ui.com rebuilt; account unchanged; no new finding
- Build check: `account.ui.com` unchanged `assets/index-D-5vDsy0.js` (sha256
  `0c2076d2…68ea`) with identical sink counts (18 dangerouslySetInnerHTML / 23
  innerHTML / 0 eval/Function/document.write/insertAdjacentHTML/srcdoc).
  `www.ui.com` **new Turbopack deploy** `dpl=1307abe3…`; all 36 initial chunks new
  (manifest `result/client-side/www.ui.com/home/javascript/manifest-session42.md`).
- New www build audit: no URL/API-driven HTML sink; `dangerouslySetInnerHTML` are
  React internals / styled-components style tags / static i18n. Only app query
  param `appview`. Account-menu reads `sso /api/sso/v1/user/self` and renders
  name/email as React text + picture as `<img src>`. New marketing routes
  (`/security`,`/uid`,`/integrations/*`, etc.) are static or redirect out of scope.
- Runtime `?link=` re-test on `/download/unifi/download-started`: `javascript:`
  and external hosts stripped; code still enforces https + hostname allowlist
  {dl.ubnt.com,dl.ui.com,fw-download.ubnt.com}. Lazy route chunks audited
  (085_aw0d4hm9j / 1o0hecik4p0yh / 1n7hzpiyv4s3i / 1sx_dchlb0l43) — only static
  translation sink.
- Server-side: no new in-scope endpoint. www `/api/geo-ip` and `/v1/announcements`
  301 to `store.ui.com` (out of scope); `/api/sso/v1/user/self` 404 on www.
- Status: 64 inventory routes unchanged (49 done / 15 blocked). No new high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/client-side/www.ui.com/traffic/session42-rebuild.txt`,
  `result/server-side/account.ui.com/session42-ledger.md`.

## Session 43 (2026-12-04T07:53Z) — rebuild only; /billing/:orgId removed; no new finding
- Build delta: `account.ui.com` rotated to `assets/index-D2KefnwA.js`
  (7,210,324 B, sha256 `5fd82858…f32ea`; previous S42 `index-D-5vDsy0.js`
  `0c2076d2…68ea`). Extracted sets: 105 `/api/...` literals **identical** to S42;
  `path:` route literals **39 vs 40 — only `/billing/:orgId` removed**; sink counts
  identical (innerHTML 23, dangerouslySetInnerHTML 18, eval/Function/document.write/
  insertAdjacentHTML/srcdoc/outerHTML 0). Secondary diff vs S30 `index-CGj0vhTX.js`
  (`970b5e85…`) shows identical API set + same single route delta => rebuild/rollback
  of known code, no new surface. `www.ui.com` unchanged (dpl `1307abe3…`).
- Restored CyberSecure subscribe postMessage bridge audited: embedded-view +
  `event.source===window.parent` + `dF` = https & registrable domain in
  {ubnt.com,ui.com,uisp.com}, Zod-validated, URLSearchParams route build; no HTML sink.
- Authenticated runtime re-check (recovered valid A `UBIC_AUTH`, exp 2027-01-01):
  `/subscriptions/cyber-secure/subscribe?gateway_hardware_id=OCS43MARKER123&org=OCS43ORG&open=OCS43OPEN`
  -> 200 SPA "Gateway not available"; marker hits in outerHTML = 0 for all three.
  `org` marker reached only out-of-scope `enterprise.svc` (400 invalid org); no
  `ips.svc` call (gateway not owned). Client-side Not Vulnerable; server-side Out of Scope.
- Operational note: maildrop OTP delivery returned empty inbox after two `200`
  send responses, so a fresh browser login was not possible; prior valid A session
  reuse only (read-only navigation).
- Status: **64 inventory routes (49 done / 14 blocked / 1 removed)**; no new
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session43-build-runtime.txt`,
  `result/client-side/account.ui.com/login/javascript/manifest-session43.md`,
  `result/client-side/account.ui.com/subscriptions-cyber-secure-subscribe/route-report.md`.

## Session 44 (2026-12-04T20:41Z) — builds unchanged; remaining sso paths tested; no new finding
- Build check: `account.ui.com` `assets/index-D2KefnwA.js` sha256 `5fd82858…f32ea`
  (identical to S43). `www.ui.com` deploy `dpl=1307abe3…` unchanged; 36/36 initial
  Turbopack chunk filenames identical to S42 manifest. No new surface.
- Fresh A email-OTP login -> `UBIC_AUTH`; `/user/self` 200.
- Newly tested (last untested in-scope sso paths):
  - `POST /api/sso/v1/suspicious/confirm` (unauth reachable) -> `400 VALIDATION_ERROR`
    (requires `confirm_token` + valid `decision`); rate-limited `429`. No token bypass.
  - `POST /api/sso/v1/suspicious/confirm/inspect` dummy token -> `INVALID_CONFIRMATION_TOKEN`.
  - `PUT/GET /api/sso/v1/legacy/user/self/email` -> `403 AUTHENTICATION_FAILED`
    (legacy change-email gated by absent `email_changeable`). No OTP bypass.
  - `sso.ui.com/captcha.js` -> static 302 to Google reCAPTCHA; `/robots.txt`
    `Disallow: /`; `/sitemap.xml` 404. Not Vulnerable.
- Login redirect parsing re-reviewed: `AP` = http(s) + registrable domain in
  {ubnt.com,ui.com,uisp.com}; `NP` = internal-route allowlist. No external/js redirect
  (same blocked `*.ui.com` prerequisite as credentialed CORS).
- Status: **64 inventory routes (49 done / 14 blocked / 1 removed)**; no new
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session44-endpoints.txt`.

## Session 45 (2026-12-05T07:21Z) — builds: account unchanged / www rebuilt; no new finding
- Build check: `account.ui.com` `assets/index-D2KefnwA.js` sha256 `5fd82858…f32ea`
  (identical to S43/S44). `www.ui.com` new Turbopack deploy `dpl=7a3f0ac4…` with all 36
  chunk filenames rotated; 18 served chunks audited (18 others 404 = partially propagated
  deploy, not a security issue). Sinks are React/axios internals only; no app-level
  `dangerouslySetInnerHTML`/`innerHTML` source→sink, no server action, only
  `/api/sso/v1/user/self` API literal (text render).
- Fresh Account A email-OTP login (password → 499 → maildrop OTP → `/login/2fa` 200 →
  `UBIC_AUTH`); `/user/self` 200.
- Newly tested (Not Vulnerable / Unresolved):
  - `POST account.svc.ui.com/zendesk/search_tickets` and `/zendesk/search_ccd` →
    `400 BAD_REQUEST "reCAPTCHA token was not provided"`; search remains captcha-gated,
    no bypass attempted. **Unresolved** (no practical route).
  - `GET /zendesk/tickets` open `[]`; `/zendesk/tickets/closed` = A's own ticket;
    `/zendesk/tickets/ccd` `[]`; `/zendesk/user` = A's own. Requester scoping holds.
  - Stored-XSS renderer: only `html_body` feeds the html-react-parser (Zendesk-escaped);
    ticket `description` is not parsed. Not Vulnerable (consistent with VULN-20261111-001).
  - Bundle message listeners re-audited: `mz` (`source===parent` + `dF` https/registrable
    allowlist + Zod) and IdP (`origin===window.location.origin`) — both safe.
- Status: **64 inventory routes (49 done / 14 blocked / 1 removed)**; no new high-impact
  finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session45-checks.txt`,
  `result/server-side/account.ui.com/session45-ledger.md`,
  `result/client-side/www.ui.com/traffic/session45-rebuild.txt`.

## Session 46 (2026-12-06T07:07Z) — builds unchanged; surface fully mapped; no new finding
- Build check: account.ui.com `assets/index-D2KefnwA.js` sha256 `5fd82858…f32ea`
  (identical to S43-S45); www/ui.com `dpl=7a3f0ac4…` (identical to S45).
- Surface diff: all 119 API literals and 39 route literals from the current bundle
  resolve to existing ledger entries; the sole unmapped path
  `/api/sso/v1/verify/verification-code` is out-of-scope `sso.ubnt.com` (404 here).
  No new route/endpoint/sink/listener.
- Registration probe: `POST sso /api/sso/v2/users` (current body + empty captcha)
  -> `403 {"detail":"invalid captcha"}`. reCAPTCHA enforced; no bypass; no account
  created. Not Vulnerable.
- Status: **72 inventory routes (57 done / 14 blocked / 1 removed)**; no new
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session46-recon-probe.txt`.

## Session 47 (2026-12-06T20:19Z) — www rebuilt (new deploy); account unchanged; no new finding
- Build check: `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd82858…f32ea` (identical to S43-S46). `www.ui.com`/`ui.com` rotated to new
  deploy `dpl=ad776059c078b388fc6517040b6e7ec19dd4320b` (prev `7a3f0ac4…`); all
  36 initial Turbopack chunk filenames new.
- New-deploy audit: 36/36 chunks served 200. Sink counts: dangerouslySetInnerHTML
  28, innerHTML 11, outerHTML/insertAdjacentHTML/document.write/eval/Function/
  srcdoc 0. All dynamic HTML arguments are static i18n/content props or
  React/axe/Emotion internals; no location/URLSearchParams/postMessage/storage/API
  source reaches them. App API literals remain `/api/geo-ip` (301 store) and
  `/api/sso/v1/user/self` only.
- Bounded new-build reflection/redirect screen: 8 routes x 6 params = 48 probes;
  no Location headers; only `/training/become-trainer` echoes the marker, and the
  value is percent-encoded inside the Next.js RSC flight payload (`%22%3E%3C…`),
  no `</script>`/`u003c` breakout. Not Vulnerable.
- Fresh Account A login succeeded (password → 499 → maildrop OTP → `/login/2fa` 200
  → UBIC_AUTH); `/user/self` 200. Test account still has no billing
  customer/org/subscription, so billing/invoice/payment/subscription routes stay
  Blocked (their data is out-of-scope `billing.svc.ui.com`). Captcha/emailed-token
  routes remain Blocked as documented.
- Status: **72 inventory routes (57 done / 14 blocked / 1 removed)**; no new
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/client-side/www.ui.com/traffic/session47-rebuild.txt`.

## Session 48 (2026-12-07T07:49Z) — builds unchanged; Zendesk create/update mass-assignment gap CLOSED (negative)
- Build check: account.ui.com `assets/index-D2KefnwA.js` sha256
  `5fd82858…f32ea` (identical S43-S47). `www.ui.com`/`ui.com` reverted to
  `dpl=7a3f0ac4aff10d9b7ae2fc06643f767b59fdb18c` (previously audited S45/S46).
  Re-derived current bundle: 104 `/api/...` literals + 42 `path:` literals (incl.
  template `/${n}${r}${i}` and `path__fOkMkdes`), all mapping to existing ledger
  entries / out-of-scope `*.svc` hosts. No new in-scope route/endpoint/sink.
- Fresh Account A email-OTP login (password -> 499 -> maildrop OTP `315630` ->
  `/login/2fa` 200 -> `UBIC_AUTH`); `/user/self` 200.
- **Zendesk create mass-assignment (resolves S34 Unresolved):** `POST account.svc
  /zendesk/ticket` with correct body shape + `status:"solved"`, `priority:"urgent"`,
  `assignee_id:1`, `organization_id:1`, `group_id:1`, `requester_id:A` -> `201`
  ticket `6209724`, but persisted `status:"new"`, `priority:"low"`,
  `organization_id:null`, `assignee_id:null`, `requester_id:A`. Only subject/comment/
  tags applied. **Not Vulnerable.**
- **Zendesk update endpoint (new):** `PUT account.svc /zendesk/ticket/{id}` exists
  (SPA unused). On A's own ticket, `{status:"open"}` / `{requester_id:B}` /
  `{priority,assignee_id,organization_id,group_id}` are ignored; only `subject`
  persists (control). `PATCH`/`POST` -> `404`. Cross-account `PUT` on B's tickets
  (`6186823`,`6133375`) -> `403`; `GET` -> `404`; `GET comments` -> `403`.
  **Not Vulnerable** (no mass assignment / IDOR).
- Cleanup: created ticket `6209724` closed (`PUT .../close` 200); requester A,
  assignee `null`. No cross-account state altered.
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.
  No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Evidence:
  `result/server-side/account.ui.com/traffic/session48-zendesk-massassign.txt`,
  `result/server-side/account.ui.com/session48-ledger.md`.

## Session 49 (2026-12-08T01:47Z) — www new deploy audited; no new surface/finding
- Build check: `account.ui.com` `assets/index-D2KefnwA.js` sha256 `5fd82858…f32ea`
  (identical S43-S48). `www.ui.com`/`ui.com` moved to a new deploy
  `dpl=4d3bc894…` (route nav served `dpl=e8a6a58…`; same chunk names). All 36
  initial chunks fetched (200) + 4 lazy route chunks captured from the live
  `/download/unifi/download-started` route.
- New-deploy audit: sink counts on new chunks — dangerouslySetInnerHTML 13,
  dynamic location.assign/replace 4, location.href= 1, createElement(script) 2,
  innerHTML 4. All `__html` args are static CSS or static CMS/i18n content; API
  literals remain `/api/geo-ip` (301) and `/api/sso/v1/user/self`; no server
  actions. No URL/postMessage/storage source reaches a sink.
- `?link=` allowlist re-confirmed safe on new build: exact-hostname check
  (`https:` + `["dl.ubnt.com","dl.ui.com","fw-download.ubnt.com"].includes(hostname)`).
  `javascript:` and `https://example.com/` stripped; only allowlisted hosts pass.
- Bounded 64-probe reflection/redirect screen on new build: only
  `/training/become-trainer` echoes the marker inside the NExt RSC flight payload,
  percent-encoded (`%22 %3C %5C %2F`), no breakout; `/contact` 301 is same-site;
  `/support` 301 fixed to help.ubnt.com. Not Vulnerable.
- Sitemap route screen: 82 URLs x 2 probes = 164 GETs on current deploy; 0 external
  `Location` headers; marker echo only on legacy Django microsite/static RSC routes
  with structural payload percent-encoded into og:url (no raw `<svg`). Not Vulnerable.
- Status: **72 inventory routes (57 done / 14 blocked / 1 removed)**; no new
  high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/client-side/www.ui.com/traffic/session49-rebuild.txt`,
  `result/client-side/www.ui.com/traffic/session49-www-chunk-hashes.txt`,
  `result/client-side/www.ui.com/traffic/session49-routes-screen.txt`.

## Session 51 (2026-12-09T11:05Z) — new builds audited (no new surface); auth re-verified
- Build: account `assets/index-ByohfFOG.js` sha256 `e346bf4d…f89d` (+10 B vs S50);
  105 API literals / 39 route literals / sink counts identical → rebuild only.
  www `dpl=a1b2886a…` new; 36/36 chunks audited → no app source→sink, no Server
  Action, no new endpoint/route. `/api/geoip` still 404; `/api/geo-ip` 301 store.
- Bounded 48-probe reflection/redirect screen: no external Location; only
  `/training/become-trainer` echoes marker percent-encoded (no breakout);
  `/contact` 301 same-site. Not Vulnerable.
- Fresh Account A email-OTP login; self endpoints 200/self-scoped; Zendesk
  requester-scoped.
- `passwordless_enabled=true`: unauth `/passwordless/options` returns WebAuthn
  options with empty allowCredentials (passkey-based; no registered passkey).
  Unresolved-by-design, not a finding.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**; no new
  high-impact finding; confirmed-vuln.txt unchanged; no Discord notification.
- Evidence: `result/client-side/www.ui.com/traffic/session51-screen.txt`,
  `result/server-side/account.ui.com/session51-ledger.md`, `result/logs/session51.md`.

## Session 52 (2026-12-10T22:22Z; continuation, decision=preserved) — new builds audited; cookie-scope finding documented
- Build delta: `account.ui.com` rotated to `assets/index-Bj_a5ntT.js`
  sha256 `4ae3e72e491df1a812b69501edb2c531fe5b52973f17d3143dc4e58d0313faa4`
  (7,185,182 B) vs S51 `index-ByohfFOG.js` `e346bf4d…`. Surface derivation:
  105 `/api` literals and 39 `path:` route literals are identical to the
  inventory; 50 absolute ui.com/ubnt.com URL literals all known hosts; sinks
  dangerouslySetInnerHTML 18 / innerHTML 23 / others 0; 4 message listeners all
  validated (Sentry/axios same-window; Megaphone `source===window.parent` +
  `OUe` https+`FL` allowlist + zod; MSP IdP exact `window.location.origin`).
  Outbound bridge `jUe()` uses `ancestorOrigins[0]`/referrer origin (prd), never
  `*`. Rebuild only, no new route/endpoint/sink/listener.
- www/ui.com new deploy `dpl=bb86664e…` (prev `a1b2886a…`); 37 chunks fetched
  (3.0 MB, all 200). API literals `/api/geo-ip`, `/api/geoip`,
  `/api/sso/v1/user/self`; sink counts dangerouslySetInnerHTML 28 / innerHTML 11
  / others 0; all `__html` args static CSS/i18n/CMS. Rebuild only.
- Runtime: fresh Account A email-OTP login (password -> `499` -> maildrop OTP
  `992565` -> `/login/2fa` 200 -> trust-device "Not now" -> `/`). Dashboard
  traffic matches the known endpoint ledger (sso self/settings/sessions/mfa/
  trusted_devices/activity/roles; account.svc zendesk/chat; cloudaccess
  create-credentials/hosts/sites; billing/cap/umr/u5g/fabric/geo/megaphone/
  storage svc hosts observed). No new in-scope endpoint.
- **New finding documented (excluded from confirmed-vuln.txt):** `UBIC_AUTH` is
  issued `Domain=.ui.com` (HttpOnly/Secure/SameSite=lax, 30-day JWT), so the
  browser sends it to third-party-hosted `*.ui.com` subdomains. Verified the
  cookie is attached to `https://status.ui.com` (Atlassian Statuspage) and that
  the captured token replays off-browser against `sso.ui.com/api/sso/v1/user/self`
  -> HTTP 200 (test Account A). Precision: the SPA's own status fetch uses
  default credentials and omits it; exposure is on user navigation /
  `credentials:'include'`. See `result/findings/VULN-20261210-001/report.md`.
  Classified as session-token/third-party disclosure (Medium) and **excluded**
  because it is not an XSS/CSTI/IDOR/BAC/open-redirect with external ATO proof
  (AGENT.md §9). No `confirmed-vuln.txt` entry, no Discord notification.
- Route ledger unchanged: **72 inventory routes (57 done / 14 blocked / 1 removed)**.

## Session 53 (2026-12-11T14:47Z; continuation, decision=preserved) — no build delta; device-token endpoints probed
- **Build delta: none.** `account.ui.com` `assets/index-Bj_a5ntT.js` sha256
  `4ae3e72e…faa4` (7,185,182 B) identical to S52. `www.ui.com`/`ui.com`
  `data-dpl-id=bb86664e…` identical to S52; 37 initial chunks. `activate.ui.com`
  unchanged. No new route/endpoint/sink/listener.
- Fresh Account A email-OTP login (password -> 499 -> maildrop OTP 454814 ->
  `/login/2fa {"token":"454814"}` 200 -> `UBIC_AUTH`); `/user/self` 200.
- **Device-login token endpoints** (`POST /api/sso/v1/user/self/token/setup` and
  `/token/login`, config-only before): OPTIONS 200; GET 405; unauth 401; `POST {}`
  400 required; strict string validation (bool/array/object 400, empty 400);
  arbitrary numeric/string/UUID token -> 404 with no user/device oracle and no
  session. No auth bypass/IDOR/mass assignment. No real device token available
  -> ownership/replay **Unresolved**.
- Runtime login redirect re-check: `?redirect=javascript:window.__ocs53=1` no
  execution; `?redirect=https://evil.example/` no navigation. Not Vulnerable.
- Recon: ui.com sitemap 82 URLs (same); account robots `Disallow: /`; www
  `security.txt` static; `/manifest.json` served SPA HTML (informational only).
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification (operator note requires a confirmed vuln; none met AGENT.md §9).
- Evidence: `result/client-side/account.ui.com/traffic/session53-build.txt`,
  `result/server-side/account.ui.com/traffic/session53-token-probes.txt`,
  `result/server-side/account.ui.com/session53-ledger.md`.


## Session 54 (2026-12-12T09:31Z) — new builds audited; bounded 7.17.0 field check
- account `index-bUTN-Kxd.js` (7.17.0, sha256 3498a6ab…c24745): routes/API/hosts/sinks/
  listeners identical to 7.16.0 -> rebuild only. www `dpl=456cac42…`: 40 chunks audited,
  same static sink/API profile -> rebuild only.
- Fresh Account A OTP login (L2). Bounded PUT /user/self field-acceptance check:
  `is_mfa_email_reset_opt_out` server-managed yet accepted+persisted (Low, excluded,
  VULN-20261212-001, reverted); `session_ttl_seconds`/`trusted_session_ttl_seconds` are
  intended settings (bundle UI + server range). Writes then hit 429 rate limit; stopped.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**. No new
  high-impact finding; confirmed-vuln.txt unchanged; no Discord notification.
- Evidence: result/client-side/account.ui.com/traffic/session54-build.txt,
  result/server-side/account.ui.com/session54-ledger.md,
  result/findings/VULN-20261212-001/, result/logs/session54.md.

## Session 55 (2026-12-13T04:15Z; continuation, decision=preserved) — www rebuild audited; mass-assignment refs closed; CORS precision
- Build delta: account.ui.com `assets/index-bUTN-Kxd.js` sha256 `3498a6ab…c24745`
  (7,219,204 B) **identical to S54** (7.17.0). activate.ui.com unchanged.
  www.ui.com new deploy candidates `dpl=d5cc6df7…` (curl edge) / `dpl=456cac42…`
  (browser edge, S54). Both rebuilds: 39/40 initial chunks audited; same API
  literals (`/api/geo-ip`, `/api/sso/v1/user/self`, `/v1/announcements`), sink
  counts and static `__html` args, and library-only postMessage listeners; no new
  dynamic route/endpoint/sink. `?link=` allowlist re-confirmed:
  `decodeURIComponent` → `URL.canParse` → `https:` + exact
  `["dl.ubnt.com","dl.ui.com","fw-download.ubnt.com"].includes(hostname)`.
- Fresh Account A email-OTP login (L2). Closed the S54 rate-limited mass-assignment
  gap: `PUT /user/self {default_mfa:<Account B email auth id>}` -> 400
  `Invalid pk "<id>" - object does not exist`; `{default_address:<B uuid|random>}`
  -> 400 same. Foreign reference fields are ownership-scoped; re-read unchanged.
  **Not Vulnerable.** (B password step reached; B OTP not delivered, no B session.)
- CORS precision (`cloudaccess.svc.ui.com`): `GET /invitations` (SigV4-only) returns
  generic API-GW 403 echoing ACAO for any origin but does not use the cookie;
  `POST /create-credentials` uses a strict allowlist (evil.com/null -> literal
  non-matching regex ACAO; only same-site https `*.ui.com` reflected). `UBIC_AUTH`
  is `SameSite=lax`, so cross-site fetch omits the cookie. Exploitation still needs
  attacker JS on a same-site `*.ui.com` origin -> Unresolved by design.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**. No new
  high-impact finding; confirmed-vuln.txt unchanged; no Discord notification.
- Evidence: `result/client-side/www.ui.com/traffic/session55-www-newdeploy.txt`,
  `result/server-side/account.ui.com/session55-ledger.md`.


## Session 56 (2026-12-13T21:16Z; continuation, decision=preserved) — no build delta; auth re-verified; stale ledger rows closed
- Build delta: none. `account.ui.com` `index-bUTN-Kxd.js` sha256 `3498a6ab…c24745`
  (7,219,204 B) identical to S54/S55; sink counts identical. `www.ui.com`
  `dpl=456cac42…` unchanged; `ui.com` apex 200. No new route/endpoint/sink/listener.
- Fresh Account A email-OTP login (499 -> maildrop OTP -> 200 -> `UBIC_AUTH`);
  `/user/self` 200; settings `passwordless_enabled:true`,
  `should_prompt_passkey_creation:true` (known S54 fields). No new fields.
- Inventory housekeeping: `POST /user/self/zendesk_user`, `GET /account-chooser`,
  `POST /zendesk/user` rows updated from stale "not tested" to their earlier
  negative results (S10/S19/S33). No re-test, no duplicate work.
- Passkey registration, CORS/cookie-scope, invite role, Zendesk HTML, avatar UUID,
  support-file IDOR remain as previously documented (tested/Unresolved by design).
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification. Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**.
- Evidence: `result/server-side/account.ui.com/session56-ledger.md`.

## Session 57 (2026-12-14T13:44Z; continuation, decision=preserved) — no build delta; cache/header checks negative
- Build delta: **none**. `account.ui.com` `assets/index-bUTN-Kxd.js` sha256
  `3498a6ab…c24745` (7,219,204 B) identical to S54/S55/S56 (account@7.17.0).
  `www.ui.com`/`ui.com` `dpl=d5cc6df7…` (same as S55), 40 chunks. `activate.ui.com`
  unchanged. No new route/endpoint/sink/listener.
- Fresh Account A email-OTP login (499 -> maildrop OTP 922673 -> `/login/2fa` 200 ->
  `UBIC_AUTH`); `/user/self` 200. No new response fields.
- New negative checks (novel): (1) www.ui.com unkeyed-header reflection / cache
  poisoning with 8 headers + unique cache-buster -> 0 reflections, static canonical;
  (2) web cache deception / shared-cache of authenticated responses -> account HTML
  `max-age=0`, `/account.css` 403, sso JSON `private/no-cache`, account.svc authed
  response not served unauthenticated (401); (3) 105 bundle `/api` literals cross-checked
  vs inventory -> all in-scope literals already tested, remainder out-of-scope/blocked;
  (4) verification-email link/host poisoning -> email is a server-generated code, no link/host influence.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**. No new
  confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
- Evidence: `result/server-side/account.ui.com/traffic/session57-checks.txt`,
  `result/server-side/account.ui.com/session57-ledger.md`.

## Session 58 (2026-12-15T13:50Z; continuation, decision=preserved) — new account build (out-of-scope fabric endpoint only)
- Build delta: `account.ui.com` new `assets/index-q8wgwIKJ.js` sha256
  `d3d2ee6de6c0ae60d74353319116454896ccffd5017e2dbb3bebca6a56c57786` (7,278,462 B).
  Routes 42=42, hosts identical, sink/listener counts identical; `/api` literals 106 -> 107
  only addition `/api/fabrics/base/msp/v1/idp/permissions/check` (fabric.svc, out of scope).
  New checkMspIdpPermissions hook + 9 UPPER IdP/license error keys. `www.ui.com`/`ui.com`
  `dpl=d5cc6df7…` unchanged; `activate.ui.com` unchanged.
- Fresh Account A email-OTP login (curl + browser MCP); `/user/self`, `/settings`, `/mfa`,
  `/roles`, `/addresses`, `/account-chooser` 200 with no new fields. Browser `/account`
  shows MSP creation UI; `fabric.svc` msp -> 403 (out of scope).
- Static review: MSP IdP listener exact-origin+type check; setup-result targetOrigin
  `window.location.origin`; consent popup URL from out-of-scope API requires MSP org;
  3DS return_url allowlisted and route blocked. No confirmed vuln.
- Route ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**.
  `confirmed-vuln.txt` unchanged (empty); no Discord notification.
- Evidence: `result/client-side/account.ui.com/traffic/session58-build.txt`,
  `result/server-side/account.ui.com/traffic/session58-auth.txt`,
  `result/server-side/account.ui.com/session58-ledger.md`.

## Session 60 (2026-12-16T20:58Z; continuation, decision=preserved) — /billing/:orgId re-added; builds audited
- Build delta: account.ui.com NEW bundle `assets/index-DyXNXtzg.js` sha256
  `3609b932cd69fb122ca939fd163d705c5dcea44957adf168fe0bfe6904a481bf` (7,316,816 B);
  route literals + `/billing/:orgId` (re-added, was removed S43); `/api` literals
  106->107 only + `/api/v2/organizations/{orgId}/sites` (enterprise.svc, out of scope).
  Sinks/listeners unchanged. www.ui.com NEW deploy `dpl=14e28755…` (40 chunks, rebuild).
- Fresh Account A email-OTP login (curl + Chrome MCP); `/user/self` 200.
- `/billing/:orgId` tested authenticated: `/billing/S60TESTORG` -> client redirect to
  fixed `/billing`, marker not reflected in DOM, no open redirect. App fired
  out-of-scope billing/enterprise/storage `.svc` org requests with orgId (400/422 for
  arbitrary string), observed only. Test account has no org; server-side out of scope.
- `www.ui.com` rebuild: 40/40 chunks 200; dsiHTML 28 / innerHTML 8 / others 0; only
  app query param `appview`; runtime `?link=evil.example` stripped. Not Vulnerable.
- Route ledger: moved `/billing/:orgId` removed -> done (client) / out-of-scope server:
  **72 routes = 58 done / 14 blocked / 0 removed**.
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord
  notification (operator note requires a confirmed vuln; none met AGENT.md §9).
- Evidence: `result/client-side/account.ui.com/traffic/session60-build.txt`,
  `result/client-side/www.ui.com/traffic/session60-www-build.txt`,
  `result/client-side/www.ui.com/traffic/session60-www-chunk-hashes.txt`,
  `result/server-side/account.ui.com/session60-ledger.md`, `result/logs/session.md`.

## Session 61 (2026-12-17T12:48Z; continuation, decision=preserved) — no build delta; content-type mass-assignment variants negative
- Build delta: **NONE**. `account.ui.com` `assets/index-DyXNXtzg.js` sha256
  `3609b932…a481bf` (7,316,816 B) identical to S60; `www.ui.com`
  `dpl=14e28755e13bc7084a6570a600b9c496f1fdb121` identical to S60; `ui.com` apex 200;
  `activate.ui.com` unchanged (`index-1CNh1WqS.js`). No new route/endpoint/sink/listener.
- Fresh Account A email-OTP login via curl; `/user/self` 200 (level 2).
- Novel negative probes: `PUT /user/self` form-urlencoded -> 415; multipart sensitive
  fields (role/is_admin/is_staff/is_superadmin/scopes/account_type/groups/mfa_required)
  -> 204 but persisted profile unchanged; `PATCH /settings` form-urlencoded -> 415;
  multipart -> generic 500 error page, settings unchanged. Not Vulnerable.
- No new confirmed high-impact finding; `result/confirmed-vuln.txt` unchanged (empty);
  no Discord notification. Route ledger unchanged: **72 routes (58 done / 14 blocked /
  0 removed)**.
- Evidence: `result/client-side/account.ui.com/traffic/session61-build.txt`,
  `result/client-side/www.ui.com/traffic/session61-www-build.txt`,
  `result/server-side/account.ui.com/traffic/session61-probes.txt`,
  `result/server-side/account.ui.com/session61-ledger.md`, `result/logs/session.md`.
