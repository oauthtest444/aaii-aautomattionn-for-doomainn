# Session 58 ledger — 2026-12-15T13:50Z (continuation, schedule run 49555252731, decision=preserved)

## Build delta
- account.ui.com NEW bundle `assets/index-q8wgwIKJ.js`
  sha256 d3d2ee6de6c0ae60d74353319116454896ccffd5017e2dbb3bebca6a56c57786 (7,278,462 B),
  served by /login 200 and loaded in browser. Prev S54–S57 bundle `assets/index-bUTN-Kxd.js`
  sha256 3498a6abe739fa650d429e9a4fe1c6157884ce7af361eaa9c1a80dd685c24745 (7,219,204 B).
- www.ui.com / ui.com apex unchanged: dpl=d5cc6df7ff8b1e495531d0e542f6d6fef51d20d9, 374,396 B.
  activate.ui.com unchanged (assets/index-1CNh1WqS.js, 200).
- Bundle diff: routes 42=42; hosts identical; sinks dangerouslySetInnerHTML 18, innerHTML 23,
  postMessage 4, eval 0; message listeners 4 (both). API literals 106 -> 107; only addition
  `/api/fabrics/base/msp/v1/idp/permissions/check` (fabric.svc, out of scope). 9 added UPPER
  i18n/error keys for MSP IdP permission/tenant errors. New checkMspIdpPermissions hook.
- MSP/IdP UI was already in old bundle (`Create an MSP Account to centrally manage` present
  in both; PROFILE_ORGANIZATION_IDP_TITLE 48x in both).
- Evidence: result/client-side/account.ui.com/traffic/session58-build.txt.

## Auth
- Fresh Account A login via curl: POST /api/sso/v1/login -> 499 (2fa) + UBIC_2FA;
  Maildrop OTP 872667 -> POST /api/sso/v1/login/2fa -> 200 UBIC_AUTH (L2).
- GET /user/self?settings=true&include=tenant, /settings, /mfa, /roles, /addresses,
  /account-chooser -> 200; no new fields vs S57.
- Browser login with MCP: login form rendered -> password -> OTP -> /account (MSP creation
  section visible). Evidence: result/server-side/account.ui.com/traffic/session58-auth.txt.

## Static review (no confirmed finding)
- MSP IdP setup listener `_ut` checks same-origin + type `msp-idp-setup-result` -> Not Vulnerable.
- `/msp/idp/setup-result` uses targetOrigin window.location.origin and fallback /#profile;
  unauth navigation redirects to /login?innerRedirect=%2Faccount; no reflection.
- Consent popup URL comes from out-of-scope fabric.svc API and requires MSP org; no attacker
  source. `/payments/3ds` return_url allowlisted; route blocked (no billing customer).

## Outcome
- No new confirmed high-impact finding; `result/confirmed-vuln.txt` unchanged (empty).
- No Discord notification (operator note needs confirmed vuln; none met AGENTS.md §9).
- Route ledger unchanged: 72 routes (57 done / 14 blocked / 1 removed).
- New out-of-scope endpoint recorded in `result/out-of-scope.txt` and inventory endpoint note.
- No writes performed except temporary test-account auth cookies in /tmp/s58 (outside repo);
  temporary files are in /tmp, not committed.
