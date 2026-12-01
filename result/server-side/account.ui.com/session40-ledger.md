# Session 40 ledger — account.ui.com (2026-12-01T01:45Z, continuation)

Session 40, decision=preserved (target_hash `3353d9c6…`). No reset.

## Build delta
- `account.ui.com` `assets/index-D7cQ-F1j.js` sha256
  `f75b4c9c740a61e5794cd7a707e81d17dad65972fe8349a39c3da8fa82fd303a`
  (7,279,731 B), last-modified 2026-11-27T16:41Z — unchanged since S33-S39.
- `www.ui.com` new Vercel deploy id `dpl=b1fe294d…` but all 36 initial chunks are
  byte-identical to the S34 manifest (verified by SHA-256) -> no new code.
- Sink recount on the served account bundle: innerHTML 23,
  dangerouslySetInnerHTML 18, eval/new Function/document.write/insertAdjacentHTML/
  srcdoc/outerHTML 0, DOMPurify 0. All 18 dSIH are React/Radix/html-react-parser
  internals; the only app-level parse target is Zendesk `html_body` (escaped by
  Zendesk; VULN-20261111-001 remains Not Vulnerable).

## Work performed (all safe, in-scope, read-only or test-account)
| # | Test | Auth | Result | Status |
|---|------|------|--------|--------|
| 1 | Fresh A email-OTP login (maildrop) -> UBIC_AUTH; `/user/self` | A | 200 | Ok |
| 2 | `OPTIONS sso /api/sso/v1/user/self` Origin matrix | none | reflects only `https://*.ui.com` + ACAC:true; `ui.com.evil.com`, `evilui.com`, `http://`, `null`, trailing-dot rejected | Unresolved (no attacker origin) |
| 3 | `OPTIONS account.svc /zendesk/user` Origin `evil.ui.com` | none | 403, no CORS | Not Vulnerable |
| 4 | `PATCH sso /api/sso/v1/user/self/settings` mass-assign `twofa_enabled/is_verified/role/roles/is_admin/accounts` | A | 200, persisted fields unchanged (`twofa_enabled:true`, `is_verified:true`) | Not Vulnerable |
| 5 | `GET sso /api/sso/v1/user/self/device` | A | server-issued session device only; no cross-user control | Not Vulnerable |
| 6 | Client-side sink re-audit of served bundle | — | no app-level sink beyond escaped Zendesk html_body | Not Vulnerable |

Evidence: `result/server-side/account.ui.com/traffic/session40-reverify.txt`,
`result/client-side/www.ui.com/home/javascript/manifest-session40.md`.

## Result
No new confirmed high-impact finding (no XSS/CSTI/IDOR/BAC/open-redirect).
`result/confirmed-vuln.txt` unchanged; no Discord notification (notification bar
not met). Route ledger unchanged: 64 inventory routes (49 done / 15 blocked).
