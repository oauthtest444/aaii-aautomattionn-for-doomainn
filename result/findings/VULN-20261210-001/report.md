# VULN-20261210-001 — Session JWT `UBIC_AUTH` is scoped to `Domain=.ui.com` and disclosed to third-party-hosted `*.ui.com` subdomains

- **Status:** Confirmed (behavior verified) — **excluded from `confirmed-vuln.txt`** (see Classification)
- **Type:** Session management / sensitive-token disclosure (not in the project's targeted
  XSS/CSTI/IDOR/BAC/open-redirect class list)
- **Severity:** Medium (can become High account-takeover if a third-party-hosted `*.ui.com`
  origin mishandles or is compromised; no external-attacker exploitation demonstrated)
- **Asset:** `https://account.ui.com` → `https://sso.ui.com/api/sso/v1/login/2fa`
- **Authentication:** user (test Account A)
- **Tested at:** 2026-12-10T22:28Z – 22:31Z

## Summary

When Account A completes login, `sso.ui.com` issues the 30-day session JWT
`UBIC_AUTH` as an `HttpOnly; Secure; SameSite=lax` cookie with
**`Domain=.ui.com`**. Because the cookie is scoped to the registrable parent
domain, the browser attaches it to **every** `*.ui.com` host, including
subdomains that are CNAMEs to third-party SaaS providers that operate outside
Ubiquiti's infrastructure:

- `status.ui.com` → `r9sjd13s1zsp.stspg-customer.com` (Atlassian Statuspage)
- `help.ui.com` → `ubnt.zendesk.com` (Zendesk)
- `secure-uploads.ui.com` → `secure-uploads.ui.com.ss-domain.com` (SendSafely)
- `community.ui.com`, `design.ui.com`, `training.ui.com`, etc.

The `UBIC_AUTH` value is a self-contained bearer JWT that authenticates the
session. It was replayed **off-browser** against `sso.ui.com` and returned
`HTTP 200` with the account profile, proving that possession of the cookie alone
equals full account access. Any of these third parties therefore receives a
replayable credential for the user's Ubiquiti account whenever the user visits
one of those `*.ui.com` properties (top-level navigation; `SameSite=lax` allows
top-level GETs).

## Reproduction

1. Log in to `https://account.ui.com/login` as the disposable test Account A
   (`tan.tiger5564@maildrop.cc`, email-OTP MFA; see `creds/test-account.txt`);
   complete `/login/2fa`.
2. Observe the `Set-Cookie` from `POST https://sso.ui.com/api/sso/v1/login/2fa`:
   `UBIC_AUTH=...; Domain=.ui.com; HttpOnly; Secure; SameSite=lax`
   (`evidence/01-login-2fa-set-cookie.txt`).
3. From the authenticated `account.ui.com` origin, request a third-party-hosted
   `*.ui.com` host with credentials, e.g.
   `fetch('https://status.ui.com/api/v2/status.json?probe=52',{credentials:'include'})`.
   The outgoing request carries `Cookie: ...; UBIC_AUTH=<session JWT>; ...`
   and the response is served by `server: AtlassianEdge` /
   `x-pollinator-metadata-service: status-page-web-pages`
   (`evidence/02-cookie-sent-to-status.ui.com.txt`). A normal top-level visit to
   `https://status.ui.com` (or `https://help.ui.com`) sends the same cookie.
4. Replay the captured `UBIC_AUTH` value with `curl` only:
   `curl -H "Cookie: UBIC_AUTH=<value>" "https://sso.ui.com/api/sso/v1/user/self?settings=true&include=tenant"`
   → `HTTP 200` with `username`, `email`, `uuid`, `is_verified`, etc.
   (`evidence/03-cookie-replay-account-takeover.txt`).

Precision note (`evidence/04`): the account SPA's own automatic
`status.ui.com` fetch uses the browser default credentials mode and does **not**
attach the cookie. The exposure is the domain-wide cookie scope applied to
third-party-hosted same-site hosts, triggered by user navigation to those
properties or any `credentials:'include'` request.

## Why this matters

- The session token is a bearer credential valid until ~30 days (this token:
  exp `2027-01-09`), independent of the browser/UA and usable from any IP.
- Ubiquiti places the token in the request path of multiple third-party SaaS
  providers (Atlassian, Zendesk, SendSafely, community platform) via
  `Domain=.ui.com`. Any of those providers (or a breach of their request logs /
  support tooling) obtains a valid Ubiquiti account credential.
- Third-party scripts on `www.ui.com` cannot read the `HttpOnly` cookie
  directly, but the cookie still travels to the third-party-hosted `*.ui.com`
  subdomains themselves.

## Relationship to prior findings

- `result/findings/cors-credentialed-reflection.md` already notes that `UBIC_AUTH`
  is scoped to `.ui.com` and demonstrated credentialed CORS reads / AWS STS
  credential minting from the wildcard `evil.ui.com` SPA. Its blocker is the lack of
  an *attacker-controlled* `*.ui.com` origin.
- This report adds the complementary, independent observation that several
  `*.ui.com` hosts which receive the cookie are **third-party-operated SaaS**
  CNAMEs (Statuspage/Zendesk/SendSafely), i.e. the credential leaves Ubiquiti's
  infrastructure on ordinary user navigation, not only in a hypothetical CORS
  scenario. It does not change the CORS item's Unresolved status.

## Classification / confirmed-vuln.txt

**`Confirmed-vuln.txt: excluded`** — the project targets only XSS/CSTI/IDOR/BAC
and `javascript:` open redirect (AGENT.md §9). This is a session-management /
third-party token-disclosure issue, and external full account takeover is not
demonstrated without assuming a malicious/compromised third-party vendor or a
user visiting a third-party-hosted `ui.com` property. It is documented here as a
real, reproducible weakness rather than as a confirmed high-impact notification
entry, to avoid a speculative `confirmed-vuln.txt`/Discord entry.

## Remediation

- Do not scope the session cookie to `Domain=.ui.com`. Issue host-specific
  cookies (e.g. `account.ui.com`, `sso.ui.com`, `unifi.ui.com`) or a
  `__Host-`-prefixed cookie (which forbids a Domain attribute).
- If cross-subdomain SSO requires a shared cookie, ensure **all** `*.ui.com`
  subdomains are Ubiquiti-operated; move third-party SaaS (Statuspage, Zendesk,
  SendSafely, community platform) to a different registrable domain (e.g.
  `*.ui.com` vs vendor domains) so the cookie is never sent to them.
- Consider shortening session TTL and binding tokens to a device/session rather
  than a long-lived domain-wide JWT.

## Affected code / infra

- `sso.ui.com` login response `Set-Cookie: UBIC_AUTH=...; Domain=.ui.com`
  (server-managed; not in the client bundle).
- DNS CNAMEs (prior recon, `result/out-of-scope.txt`): `status.ui.com` →
  Statuspage, `help.ui.com` → Zendesk, `secure-uploads.ui.com` → SendSafely.
