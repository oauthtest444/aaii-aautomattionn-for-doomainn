# Session 60 — /billing/:orgId re-added route + build delta (2026-12-16T21:04Z UTC)

## Build delta
- account.ui.com new bundle assets/index-DyXNXtzg.js
  sha256 3609b932cd69fb122ca939fd163d705c5dcea44957adf168fe0bfe6904a481bf
  (7,316,816 B) vs S58/S59 index-q8wgwIKJ.js d3d2ee6d… (7,278,462 B).
- Diff: route literals + `/billing/:orgId` (re-added; removed S43). /api literals
  106 -> 107: only + `/api/v2/organizations/{orgId}/sites` on
  https://enterprise.svc.ui.com (out-of-scope component). Sinks/listeners unchanged.

## Account A auth (test-owned creds)
Fresh email-OTP login via curl: POST /api/sso/v1/login {user,password} -> 499
UBIC_2FA -> maildrop code 187167 -> POST /login/2fa {token} -> 200 UBIC_AUTH.
GET /user/self -> 200 (uuid d8946fad-2b8e-4cf0-82c5-5d955b57b829; organization null).

## Route /billing/:orgId (account.ui.com, authenticated Account A, browser MCP)
- Navigated to https://account.ui.com/billing/S60TESTORG -> server returned SPA (200);
  client redirected to https://account.ui.com/billing. No reflection of S60TESTORG
  in DOM (document.body.innerText excludes marker). Fixed pathname redirect
  (`Navigate replace` to `/billing`, search/state preserved), no external redirect.
- Static analysis of component c5t->l5t: orgId from useParams is only (a) matched
  against cached enterprise.svc organizations list (refetched if absent) and
  (b) passed to <uX orgId> provider / API query keys. Not written to any DOM sink.
- App-initiated requests observed before redirect:
  GET https://enterprise.svc.ui.com/api/v1/organizations?status=active [200]
  GET https://billing.svc.ui.com/api/v2/organizations/S60TESTORG/subscriptions?... [400]
  GET https://billing.svc.ui.com/api/v2/organizations/S60TESTORG/invoices/available-years [400]
  GET https://storage.svc.ui.com/v1/organizations/S60TESTORG/subscription-availability [422]
  All these API hosts are non-approved *.svc.ui.com components (out of scope);
  observed only, no active testing. Test account has no organization/billing
  customer, so a valid own-org flow could not be exercised.
- Client-side: Not Vulnerable (fixed redirect, no sink/open redirect).
- Server-side: Out of Scope / Unresolved (no org membership; org APIs on
  billing/enterprise/storage *.svc hosts outside approved components).

## Outcome
- No new confirmed high-impact vulnerability. result/confirmed-vuln.txt unchanged.
- Route ledger: /billing/:orgId moved from `removed` -> `done` (client) /
  out-of-scope server. Ledger: 72 routes = 58 done / 14 blocked / 0 removed.
