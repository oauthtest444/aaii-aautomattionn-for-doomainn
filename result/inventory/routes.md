# Route Inventory — account.ui.com (SPA)

Discovered from route config in `assets/index-BAUIMHQa.js`.

| # | Route | Auth | Status | Notes |
|---|-------|------|--------|-------|
| 1 | /login | no | done | login email+password; 2FA; rate limit |
| 2 | /login/mfa | partial | done | email OTP accepted |
| 3 | /login/change-email | partial | done | legacy self-scoped email change |
| 4 | /login/change-email/confirm | partial | blocked | email_changeable absent; confirm not exposed |
| 5 | /login/create-passkey | partial | blocked | no registered passkeys; webauthn options -> not found |
| 6 | /login/trust-device | partial | done | device registration (204); trusted-device TTL 1y |
| 7 | /register | no | blocked | POST /api/sso/v2/users needs private-key+captcha+devicecheck attestation |
| 8 | /verify | no | blocked | verification id is emailed request id; auth user -> / |
| 9 | /verify/verification-code/:uuid | no | blocked | uuid= user/zero/1 -> 404; needs emailed request id |
| 10 | /reset-password | no | blocked | reCAPTCHA + anti-bot required |
| 11 | /reset-password/password-reset-uuid/:uuid | no | done | needs emailed reset id; user uuid -> 404 |
| 12 | /account | yes | done | self profile; mass-assignment ignored |
| 13 | /profile | yes | done | client-side redirect to `/account` |
| 14 | /security | yes | done | MFA/sessions/devices/addresses; IDOR protected |
| 15 | /security/suspicious/confirm | yes | blocked | inspect/confirm need emailed confirm_token |
| 16 | /billing | yes | blocked | L2 UI loads; billing.svc 404 Customer not found; billing.svc outside approved scope |
| 17 | /billing/:orgId | yes | done | S60: route re-added in `index-DyXNXtzg.js`; arbitrary orgId -> fixed redirect `/billing`, no reflection/sink/open redirect; org APIs on out-of-scope billing/enterprise/storage *.svc observed only |
| 18 | /invoices | yes | done | L2: redirects to /billing (empty) |
| 19 | /invoices/:invoiceId | yes | blocked | no invoice ids (no billing customer) |
| 20 | /payments | yes | done | L2: redirects to /billing; no payment methods |
| 21 | /payments/3ds | yes | blocked | no payment/3DS flow without billing customer |
| 22 | /subscriptions | yes | done | L2: redirects to /billing (empty) |
| 23 | /subscriptions/:service | yes | blocked | no subscriptions on test account |
| 24 | /subscriptions/cloud-storage/subscribe | yes | blocked | no subscription context; no purchase path exercised |
| 25 | /subscriptions/site-support/subscribe | yes | blocked | feature flag allowSiteSupportSubscribe=false |
| 26 | /requests | yes | done | Zendesk own tickets only |
| 27 | /requests/:ticketId | yes | done | cross-account comments 403 |
| 28 | /supportform | yes | done | client-side redirect to `/requests` |
| 29 | /supportform-uisp | yes | done | redirect to `/requests` with `isUISPForm` state |
| 30 | /supportform-umr | yes | done | redirect to `/requests` |
| 31 | /mysupport | yes | done | client-side redirect to `/requests` |
| 32 | /backups | yes | done | L2: page renders; no backups; cloudaccess hosts/backups empty |
| 33 | /switch | yes | done | logout + login_hint; redirect AC()-validated |
| 34 | /activate | no | done | fixed client-side redirect to `https://activate.ui.com` (no user-controlled target) |
| 35 | /logout | yes | done | GET logout clears `.ui.com` auth cookies (VULN-20261110-004, low) |
| 36 | /idp/login-result | no | blocked | POST needs server-issued state (STATE_MISSING) |
| 37 | /msp/idp/setup-result | no | done | postMessage targetOrigin = window.location.origin |

## unifi.ui.com (Site Manager SPA, wildcard `*.ui.com`) — Session 10
| # | Route | Auth | Status | Notes |
|---|-------|------|--------|-------|
| U1 | /invite/:verificationToken?/:hostId? | yes | done | `?role=` (admin\|owner) forwarded to `confirm-invitation`; VULN-20261114-001 (Unresolved) |
| U2 | /invite-network-server/:verificationToken?/:hostId? | yes | done | same deep-link role flow |
| U3 | /create-cloud-console | yes | pending | not created (would provision real infra) |
| U4 | /consoles, /network-servers, /vantage-points, /iam, /invitations/organizations | yes | done | SPA routes; API access via SigV4, empty for test account |

## www.ui.com marketing microsite (Session 11 refresh) — bundle `index-Dyxt5MIq.js`
| Route | Status | Notes |
|-------|--------|-------|
| `/download` (+ `?product_line=`) | done | param inert (no reflection) |
| `/download/releases/:slug` | done | slug only into React `<Head>` (escaped `<meta>`); no injection |
| `/download/software/:slug` | done | same as above |
| `/download/:productGroupId` | done | static |
| `/download/unifi/download-started` (+ `?link=`) | done | `link` requires https + host allowlist `dl.ubnt.com/dl.ui.com/fw-download.ubnt.com`; stripped otherwise |
| `/` and static pages (`?s=`,`?l=`,`appview=`) | done | store/language enum-validated then stripped; no open redirect |

## activate.ui.com (newly observed `ui.com` host; S3 SPA `index-1CNh1WqS.js`) — Session 11
| Item | Status | Notes |
|------|--------|-------|
| `/` + arbitrary paths | done | 200 SPA fallback; `serial/code/token/redirect/next` markers not reflected |
| Device-login code entry | observed | `POST sso.ui.com/api/sso/v1/user/self/token/setup` -> `device_name`, then `/token/login`; auth required |
| CORS on token endpoints | observed | reflects any `*.ui.com` Origin with credentials (known CORS class, Unresolved) |

## www.ui.com Next.js/Turbopack rebuild (Session 21) — App Router on Vercel
| Item | Status | Notes |
|------|--------|-------|
| `/` + static routes (`/us/en/...`) | done | middleware rewrites to `/us/en`; no user-input sinks |
| `/download/[productFamily]` | done | unknown -> 404; param percent-encoded in RSC payload + `canonical`/`og:url`; no breakout |
| `/download/software/[slug]` | done | same encoding; no HTML/JSON-LD injection |
| `/download/unifi` | done | 200 (5.5MB); data from `download.svc` `/v2/downloads` (out of scope) |
| `/download/unifi/download-started` (`?link=`) | done | allowlist re-confirmed in chunk `3h4qiliw__8ql.js` (https + dl.ubnt.com/dl.ui.com/fw-download.ubnt.com) |
| `x-middleware-subrequest` (CVE-2025-29927) | done | payloads ineffective; middleware still rewrites `/us/en` |
| Open-redirect probes (`//`, `%2f%2f`, `?redirect=`) | done | 404/inert, no `Location` |
| Next.js Server Actions | done | none present (0 `createServerReference` ids) |

## www.ui.com Next.js redeploy (Session 28) — dpl `cf2ef489…`
| Route | Status | Notes |
|-------|--------|-------|
| `/identity/qrcode/desktop/bt_pairing` | done | marketing/static "UniFi Endpoint" page; no query/path source reflected; `?code`/`?token` inert; sibling unknown subpaths + `/identity` 302 -> `/endpoint`. No sink. |
| `/ui-care`, `/ultra`, `/endpoint`, `/cloud-storage` (+ other static marketing routes in `02aqcd17vx73t.js`) | done | static marketing pages; static-config links only |

## account.ui.com Session 30 (new build `index-CGj0vhTX.js`)
| Route | Auth | Status | Notes |
|-------|------|--------|-------|
| `/subscriptions/cyber-secure/subscribe` | yes | done | new CyberSecure subscribe route (feature flag on). Reads `gateway_hardware_id`/`host_id`/`org`/`open`/`payment_intent`; no DOM reflection/sink; client-side owned-device check; sensitive calls on `ips.svc`/`enterprise.svc` (out of scope). Client-side Not Vulnerable; server-side Out of Scope. |

## unifi.ui.com Session 30 (new Site Manager deploy)
| Route | Auth | Status | Notes |
|-------|------|--------|-------|
| `/iam/roles`, `/iam/roles/:roleId`, `/iam/roles/new`, `/iam/all-sites` | yes | done | empty "Get started with UniFi" state for A (no org/MSP); MSP API 403 |
| `/msp`, `/msp/customers`, `/msp/team` | yes | done | no MSP membership (`403 no_msp_membership`); empty state |
| `/account/info`, `/orgsettings`, `/consoles/:hostId/devices` | yes | done | self/empty state; no user-controlled sink |

## account.ui.com Session 31 (new build audit / route completeness)
| # | Route | Auth | Status | Notes |
|---|-------|------|--------|-------|
| 38b | `/` | yes | done | root index (component `BRt`); authenticated dashboard widgets; no user-controlled source/sink |
| 38c | `/subscribe` | yes | done | client-side router `WKt`->`UKt`: `?product=cloud-storage|site-support|cyber-secure` -> internal `/subscriptions/*` built with `encodeURIComponent`/`URLSearchParams`; unknown -> `/subscriptions`. No external redirect/sink |
| 38d | `/ccpa-request/` (www) | no | done | legacy microsite; third-party OneTrust privacy-portal iframe; no app source/sink |
| 38e | `/gdpr-request/` (www) | no | done | same OneTrust iframe wrapper |
| 38f | `/global-request/` (www) | no | done | same OneTrust iframe wrapper |

## ui.com apex (Session 37, unauthenticated)
| Route | Status | Notes |
|-------|--------|-------|
| `/` (apex `ui.com`) | done | `200`; serves the same Next.js `www.ui.com` app (372,457 B) |
| `/legal/privacypolicy/` | done | `200`; static legal page; query markers not reflected |
| `/legal/termsofservice/` | done | `200`; static legal page |
| `/cyber-secure` | done | `404` |

## www.ui.com legacy microsite (Session 38, unauthenticated) — Django template, `content-cdn` scripts
| Route | Status | Notes |
|-------|--------|-------|
| `/support/warranty/` | done | full request URI reflected percent-encoded into `og:url` + inline `$.fn.globals` script; runtime no JS execution; Host spoof 403. Not Vulnerable |
| `/compliance/` | done | same encoded reflection. Not Vulnerable |
| `/distributors/`, `/contact/` | done | same legacy template; newsletter form only, no source->sink |
| `/newsletters/` | done | legacy Django; GET 200 sets `csrftoken`; POST without CSRF -> 403. Not Vulnerable |
| `/wafflejs` | done | static feature-flag JS (constants only) |
| `/search/` | done | empty response; no results page / no reflection |

## www.ui.com Sitemap completeness (Session 39)
- Live `sitemap.xml` lists 82 URLs; the live account SPA route table (backtick `path:`
  literals) is 39 paths — all already inventoried.
- All 82 www sitemap URLs were reflected-parameter screened (`?ocs39="><svg/onload=...>`):
  0 raw reflections (legacy Django pages percent-encode).
- Additional routes verified no-sink (reflected-param + open-redirect probe): `/training/become-trainer`,
  `/eula/`, `/legal/`, `/partner-hub`, `/site-support`, `/trust-center`, `/whats-new`,
  `/cloud-gateways/resource-calculator`.

## Session 55 re-audit (no route change)
- account.ui.com bundle unchanged (same 39 route literals / 105 API literals).
- www.ui.com new rebuilds `d5cc6df7…`/`456cac42…`: dynamic routes unchanged
  (`/download/[productFamily]`, `/download/software/[slug]`,
  `/download/unifi/download-started`, `/identity/qrcode/desktop/bt_pairing`,
  `/training/become-trainer`, `/contact`); all other literals are static marketing
  link config. No new route to test.
- Ledger unchanged: **72 routes (57 done / 14 blocked / 1 removed)**. Only `U3
  /create-cloud-console` remains "pending" and is intentionally not exercised
  (would provision real cloud infrastructure).

## Session 57 note (2026-12-14)
- No build delta; route ledger unchanged at **72 routes (57 done / 14 blocked / 1 removed)**.
- New negative checks only (no route changes): www.ui.com unkeyed-header reflection/cache
  poisoning (0 hits) and web cache deception/shared-cache of authenticated responses
  (no leak). See `result/server-side/account.ui.com/session57-ledger.md`.

## Session 59 note (2026-12-16)
- Builds: account.ui.com unchanged (`index-q8wgwIKJ.js` `d3d2ee6d…`); www.ui.com NEW
  deploy `dpl=e1a190d4…` (40 chunks, sinks 28/11 unchanged, `?link` allowlist intact,
  runtime evil link stripped). No new route: ledger unchanged **72 routes
  (57 done / 14 blocked / 1 removed)**.
- Endpoint-level negatives (no new route): `POST /api/sso/v1/user/{uuid}/roles/beta`
  server-scoped (204 self / 403 foreign uuid / 401 unauth); BOLA query overrides on
  `/user/self/{activity,sessions,addresses}` ignored. See
  `result/server-side/account.ui.com/session59-ledger.md`.


## Session 60 note (2026-12-16)
- `account.ui.com` new bundle `index-DyXNXtzg.js` (`3609b932…`): only route change is
  re-added `/billing/:orgId` (S43 removal reverted). Tested authenticated Account A:
  `/billing/S60TESTORG` -> fixed client redirect to `/billing`, no marker reflection
  in DOM. Server-side org APIs are on non-approved `billing.svc`/`enterprise.svc`/
  `storage.svc` hosts (out of scope, observed only); no org on test account.
- `www.ui.com` new deploy `dpl=14e28755…` (40 chunks): rebuild only; no new route/sink;
  `?link=` evil URL stripped at runtime.
- Ledger: **72 routes = 58 done / 14 blocked / 0 removed**.

## Session 61 note (2026-12-17)
- No build delta: account.ui.com `index-DyXNXtzg.js` (`3609b932…`) and www.ui.com
  `dpl=14e28755…` identical to S60; activate.ui.com unchanged. No new route to test.
- Ledger unchanged: **72 routes (58 done / 14 blocked / 0 removed)**. Novel
  content-type mass-assignment probes on existing SSO endpoints were negative.
