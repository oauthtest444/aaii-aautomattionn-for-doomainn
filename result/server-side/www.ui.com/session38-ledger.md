# Session 38 — server-side ledger (www.ui.com legacy microsite + sso.ui.com)

- Timestamp: 2026-11-29T20:24Z
- Scope: approved components only (www.ui.com, sso.ui.com, account.ui.com,
  account.svc.ui.com, cloudaccess.svc.ui.com, activate.ui.com, unifi.ui.com).
- Build check: account `index-D7cQ-F1j.js` sha256 `f75b4c9c…303a` (unchanged);
  www Next deploy `dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60` (unchanged);
  activate `index-1CNh1WqS.js` (unchanged); unifi.ui.com -> 302
  `account.ui.com/login?redirect=…` (no open redirect). No new code.

## Newly tested (in-scope)

| Method | Path | Host | Auth | Status | Result |
|--------|------|------|------|--------|--------|
| GET | /api/sso/v1/legal | sso.ui.com | none | 200 | Static JSON `{rev_terms,rev_privacy,rev_terms_aircrm}` (2013/2015 revision ids). No input, no sink. Not Vulnerable |
| POST | /api/sso/v1/legal | sso.ui.com | none | 405 | `METHOD_NOT_ALLOWED`. Not Vulnerable |
| GET | /newsletters/ | www.ui.com | none | 200 | Legacy Django page; sets `csrftoken` + `AWSALB` cookies. No reflection sink. |
| POST | /newsletters/ | www.ui.com | none | 403 | CSRF token required (Django 403). No unauth state change. Not Vulnerable |
| GET | /support/warranty/?q=<payload> | www.ui.com | none | 200 | Query reflected only as percent-encoded text in `og:url` + inline globals script. Not Vulnerable |
| GET | /compliance/?q=<payload> | www.ui.com | none | 200 | Same encoded reflection. Not Vulnerable |

## Open-redirect probes (no attacker-controlled Location)

| URL | Code | Location |
|-----|------|----------|
| `sso /api/sso/v1/logout?redirect=https://evil.example/x` | 302 | `https://account.ui.com/login` |
| `sso /api/sso/v1/logout?redirect=javascript:alert(1)` | 302 | `https://account.ui.com/login` |
| `sso /api/sso/v1/legal?redirect=https://evil.example/x` | 200 | none |
| `account /login?redirect=https://evil.example/x` | 200 | none (SPA; fixed client redirect) |
| `account /login?redirect=javascript:alert(1)` | 200 | none |
| `account /switch?redirect=https://evil.example/x` | 200 | none |

## Notes / non-findings

- `images.svc.ui.com/?u=` image proxy is referenced by www `<img>` tags but is a
  `*.svc.ui.com` host outside the approved component list (recorded in
  `result/out-of-scope.txt`). Not tested (SSRF probing would also require a
  tester-controlled destination).
- Legacy microsite `/newsletters/` form is CSRF-protected; not a high-impact
  issue.
- No new endpoint, no mass-assignment/IDOR surface, no confirmed finding.

## Evidence

- `traffic/session38-sso-legal.txt`
- `traffic/session38-newsletters.txt`
- `traffic/session38-open-redirect.txt`
- Client-side: `result/client-side/www.ui.com/support-warranty/route-report.md`
