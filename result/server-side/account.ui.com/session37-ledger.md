# Session 37 ledger — 2026-11-29 (continuation, decision=preserved)

## Build deltas
- `account.ui.com`: unchanged `assets/index-D7cQ-F1j.js` (7,279,731 B, sha256
  `f75b4c9c740a61e5794cd7a707e81d17dad65972fe8349a39c3da8fa82fd303a`).
- `www.ui.com`: edge `dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60`; no new code.
- `activate.ui.com` `assets/index-1CNh1WqS.js`; `unifi.ui.com` SPA
  `main-0.b06362b80fbfc61f.js` (sha256 `d2ea5d543f196b3834a8ab78d33ff8418a9b6aa761ee3518e985e41defc5d048`).
- Wildcard `*.ui.com` still 302 → `account.ui.com/login?redirect=<requested>` and
  serves the identical Site Manager SPA only when authenticated. No build change
  since S36.

## Passive subdomain recon (crt.sh) — classified OUT of approved scope, not tested
Single low-volume GETs to production-looking hosts only. Newly observed hosts:
`techspecs.ui.com`, `solutions.ui.com` (UID Enterprise Workspace), `supplier.ui.com`,
`training.ui.com` (Moodle), `var.ui.com`, `material.ui.com`, `uisp.ui.com`. All are
outside the approved component list (apex/`www`/`account`/`sso`/`account.svc`/
`cloudaccess.svc`); recorded in `result/out-of-scope.txt`. No in-scope testing done.

## Site Manager release-notes raw-HTML renderer — analyzed, NOT a finding
- `main-7.8d401a13358c5b3e.js` (~offset 1190000-1195000) renders release notes via
  `html-react-parser`/`dangerouslySetInnerHTML` from
  `important_notes/new_features/improvements/bugfixes/known_issues[].content`.
- Fetch URL is `e.url ?? ${community.releases}/${name}/${version}`; `name`/`version`
  are lowercased path segments taken from the clicked release-notes anchor (not from
  `location`/search/hash). `e.url` is never supplied by callers.
- Content source is vendor-controlled `community.ui.com`; `name`/`version` are not
  attacker-controlled and cannot retarget the host (template stays on the community
  host even with `//` or absolute-looking segments). Latent sink only — **Not
  Vulnerable** (no attacker-controlled raw HTML reaches it).
- Other `dangerouslySetInnerHTML`/`innerHTML` hits across the 15 chunks are React
  internals / Radix ScrollArea static CSS.

## Account-bridge origin predicate — re-verified, same blocked prerequisite
- `main-0` `portal:account-bridge`: `window.addEventListener("message", I)` with
  `I=e=>{if(!t(e.origin))return; …}`; predicate
  `v=e=>{try{return new URL(e).hostname.endsWith(".ui.com")}catch{return!1}}`
  (default `isTrustedOrigin`).
- Suffix check accepts any `*.ui.com` host (incl. http and any port) but rejects the
  apex `ui.com`, `evilui.com`, `foo.ui.com.evil.com`, trailing-dot, and `@`/`:`/`/`
  smuggling variants. Envelope requires `reporter==="unifi-account"`, `version===1`,
  schema-validated events. Same prerequisite as the CORS item: an attacker-controlled
  `*.ui.com` origin. **Not Vulnerable** as-is; remains blocked.

## UID portal `?from=uid&token=` handling — analyzed, unresolved hypothesis only
- `main-0` UID config (`portal:uid-config`): reads `?from=uid`, then
  `env` (requires `X-UID-CODE-VERIFIER` cookie) or `token`, plus optional `domain`,
  and stores `{uidEnv|uidToken, uidVerifier, domain}` in localStorage.
- `domain` is validated by constructing `https://${domain}${suffix}/portal` and
  requiring `href===built && hostname===domain+suffix`; suffix is a fixed map
  (`.ui.com` / `.uidpreview.com` / `.dev.uidpreview.com`). No path/host injection —
  **no open redirect**.
- `token` is sent as `Authorization: Bearer uid:<token>` only to fixed per-env UID
  hosts (`.../account/info`, `.../ncaAuth.createCredentials`), never to a
  URL-derived host. The SPA that consumes it only loads after the `*.ui.com` server
  redirect to login, i.e. post-auth. So a crafted `?from=uid&token=<attacker token>`
  link is at most a **login-CSRF / account-linking** vector (victim authenticates the
  UID subsystem as the attacker); it is not an auth bypass and not token exfiltration.
- Not reproducible here: Account A is not UID-provisioned, so the exchange cannot be
  driven to a meaningful state. Recorded as an unresolved hypothesis
  (`result/unresolved.md` §24), not a confirmed finding.

## `location.*` source→sink sweep (Site Manager chunks) — no URL→DOM XSS
- `location.pathname/search/hash` uses are routing (`useHistory`), analytics
  (path/href "SANITIZED"), URLSearchParams flag toggles (`debug-crossorigin`,
  `orgPeopleOnConsole`, `newPeoplePage`, `host`, `orgId`, `inviteCode`,
  `noBoulevardCacheRestore`, `from/env/token/domain`, `site`, `webrtc`), and
  `replaceState` cleanup. No location value flows into `innerHTML`,
  `dangerouslySetInnerHTML`, `eval`, or `document.write` in these bundles.

## Result
- No new confirmed high-impact finding. `confirmed-vuln.txt` unchanged.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**; 114 endpoints covered.
- No Discord notification (notification bar not met).
- Blocked items unchanged: credentialed CORS on `sso.ui.com`/`account.svc`
  (needs attacker-controlled `*.ui.com` origin); unifi invite role escalation
  `VULN-20261114-001`.
