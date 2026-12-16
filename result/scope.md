# Scope

## Target entries (from `data/targets.txt`)
- Domain-only target: `ui.com`
- Operator note references account subdomain: `https://account.ui.com/login`
- Credentials available for `https://account.ui.com/login` (Test Account A and B).

## Classification
- Domain-only target: `ui.com` and its explicitly approved components (same-origin
  hosts discovered within the ui.com domain, e.g. `www.ui.com`, `account.ui.com`).
- No URL list provided.

## User Instructions (restated)
- Discover all interesting and unique UI routes and API endpoints on the target.
- Visit each UI route one-by-one with Chrome MCP; wait 5-10s for JS to load.
- Test both client-side and server-side bugs per route, completing one route fully
  (test + document) before moving to the next.
- Maintain a progress report: total routes, fully tested, pending, which are done.
- Before testing each route, read client-side and server-side skill files and
  follow them exactly.
- Per-route report: client-side findings, server-side findings, route completion status.
- Create two test accounts on the target subdomain and save credentials for
  testing; if account creation is not possible, test unauthenticated endpoints only.
- Do not ask questions; make reasonable decisions.
- Final goal: identify valid, impactful, reportable vulnerabilities.
- If a confirmed vuln is found, send a Discord notification to the provided webhook.

## Authorization source / assumptions
- Authorization is asserted by the repository's `data/` scope. Only assets under
  the `ui.com` domain that are explicitly part of the target are tested.
- Test accounts in `creds/test-account.txt` are disposable/public test accounts.

## In-scope components
- `ui.com` (apex, redirects to www)
- `www.ui.com`
- `account.ui.com` (login/account flows; explicitly referenced in operator note and creds)

## Out-of-scope components
- Any third-party origin, CDN, partner, acquisition, or unrelated subdomain not
  explicitly listed. Discovered out-of-scope assets are recorded in
  `result/out-of-scope.txt`.

## Program restrictions
- No destructive/disruptive testing, no DoS/load/stress, no brute force, no mass
  fuzzing, no real-user data access, no social engineering.
- Use only test-owned data/accounts; harmless payloads.
- Respect rate limits and program policy; stricter rule wins.

## Session 5 scope notes
- Added `https://www.ui.com/` client-side review (already listed as in-scope component).
- Performed passive certificate-transparency enumeration of `ui.com` only; no DNS
  brute force and no probing of unrelated subdomains was performed.
- `*.svc.ui.com` services other than `account.svc.ui.com` / `cloudaccess.svc.ui.com`,
  `store.ui.com`, and non-`ui.com` domains remain out of scope and are recorded in
  `result/out-of-scope.txt`. No scope expansion was performed.

## Session 38 scope notes
- Reviewed legacy Django microsite routes served on `www.ui.com`
  (`/support/warranty/`, `/compliance/`, `/distributors/`, `/contact/`,
  `/newsletters/`, `/wafflejs`, `/search/`) because they are on an approved
  component (`www.ui.com`) and were listed by the live `www.ui.com/sitemap.xml`.
  Only unauthenticated, read-only GETs plus one empty CSRF POST were made.
- `images.svc.ui.com/?u=` image proxy remains a `*.svc.ui.com` host outside the
  approved component list; observed only, not tested (recorded in
  `result/out-of-scope.txt`). No scope expansion performed.

## Session 39 scope notes
- Builds unchanged; no new code or route. Re-verified scope stays `ui.com` apex,
  `www.ui.com`, `account.ui.com`, and the tested in-scope API hosts (`sso.ui.com`,
  `account.svc.ui.com`). Bounded unauth discovery only; no scope expansion.
- www.ui.com live `sitemap.xml` (82 URLs) screened for reflected params and redirects
  (in-scope marketing microsite, unauthenticated GETs only).

## Session 47 scope notes
- Re-verified build delta only on approved components: `account.ui.com`
  (unchanged bundle) and `www.ui.com`/`ui.com` (new deploy
  `dpl=ad776059…`, 36 rotated Turbopack chunks). Audited the new chunks and ran a
  bounded 48-probe reflection/redirect screen on 8 `www.ui.com` routes; no
  Location header and only percent-encoded RSC reflection. Out-of-scope
  `billing.svc.ui.com` remains observed-only; no scope expansion.

## Session 53 scope notes
- Re-verified approved components only: `account.ui.com` (unchanged bundle
  `index-Bj_a5ntT.js`), `www.ui.com`/`ui.com` (unchanged `dpl=bb86664e…`),
  `sso.ui.com` (fresh test-A session + device-token endpoint probes),
  `activate.ui.com` (unchanged), and read-only `ui.com/sitemap.xml`.
- Operator instruction from `data/targets.txt` (Session 53 read): create two test
  accounts and, **if a confirmed vuln is found**, send a direct Discord
  notification to the operator-provided webhook. Test Accounts A and B already
  exist in `creds/` and were used; no new accounts were needed or created.
  No finding met the AGENT.md §9 confirmed high-impact bar this session, so no
  Discord notification was sent and `result/confirmed-vuln.txt` remains empty.
  The CI workflow's normal notification path remains authoritative for confirmed
  entries.
- No scope expansion; out-of-scope `*.svc`/third-party hosts were not tested.

## Session 54 scope notes (2026-12-12T09:31Z)
- Re-verified approved components only: account.ui.com (new bundle 7.17.0), www.ui.com/ui.com
  (new deploy dpl=456cac42…), plus read-only maildrop OTP for the existing test Account A.
- No scope expansion. New static dev/stg host literals seen in www marketing JS
  (e.g. embed.staging.api.agents.stg.ui.com) were observed only, not tested.
- Operator Discord note re-read; no confirmed high-impact finding met AGENT.md §9, so no
  direct notification was sent and result/confirmed-vuln.txt remains unchanged.


## Session 56 scope notes (2026-12-13T21:16Z)
- Re-verified approved components only: `account.ui.com` (unchanged bundle
  `index-bUTN-Kxd.js` `3498a6ab…`), `www.ui.com` (unchanged `dpl=456cac42…`), and
  the `ui.com` apex. Fresh test-Account-A email-OTP login (test-owned creds only).
- No scope expansion. No out-of-scope host tested. Operator Discord note re-read:
  no confirmed high-impact finding met AGENT.md §9, so no notification was sent and
  `result/confirmed-vuln.txt` remains unchanged.

## Session 59 scope notes (2026-12-16T08:27Z)
- Re-verified approved components only: `account.ui.com` (unchanged bundle
  `index-q8wgwIKJ.js` `d3d2ee6d…`), `www.ui.com`/`ui.com` (new deploy `dpl=e1a190d4…`,
  40 chunks audited, runtime `?link=` safe), plus read-only maildrop OTP for test Account A.
- No scope expansion. New out-of-scope refs only (`embed.resolve.ui.com`,
  `embed.staging.api.agents.stg.ui.com` Ada AI embed; `academy/experts/installers/partner/ir`
  `.ui.com` marketing hosts) were observed, not tested.
- Operator Discord note re-read: no confirmed high-impact finding met AGENT.md §9, so no
  notification was sent and `result/confirmed-vuln.txt` remains unchanged.
