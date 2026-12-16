# Endpoint Inventory

Bases: `https://sso.ui.com` (SSO), `https://account.svc.ui.com` (account BE),
`https://fabric.svc.ui.com` (MSP), `https://billing.svc.ui.com`, `https://enterprise.svc.ui.com`.
All requests used test accounts A/B. Cookies: `UBIC_AUTH` (HttpOnly, `.ui.com`, SameSite=Lax).

| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /api/sso/v1/login/email | sso | no | 200 | login method discovery (user enum) |
| POST | /api/sso/v1/login | sso | no | 200 | password login -> 2FA challenge |
| POST | /api/sso/v1/login/2fa | sso | partial | 200 | email OTP accepted |
| POST | /api/sso/v1/logout | sso | yes | 200 | |
| GET | /api/sso/v1/user/self?settings=true&include=tenant | sso | yes | 200 | full self profile |
| PUT | /api/sso/v1/user/self | sso | yes | 204/400 | `role/roles/is_admin/permissions/accounts` ignored; `email` -> 400 |
| GET | /api/sso/v1/user/self/activity | sso | yes | 200 | self only; `?uuid=B` ignored |
| GET/DELETE | /api/sso/v1/user/self/sessions | sso | yes | 200/404 | other user's session id -> 404 |
| GET/POST/DELETE | /api/sso/v1/user/self/trusted_devices | sso | yes | 200/204 | other user's device delete -> 204 no-op |
| GET | /api/sso/v1/user/self/mfa | sso | yes | 200 | lists authenticator ids |
| GET/PUT | /api/sso/v1/user/self/mfa/email/{id} | sso | yes | 405 | method not allowed |
| DELETE | /api/sso/v1/user/self/mfa/email/{id} | sso | yes | 404 | other user's id -> not found |
| POST | /api/sso/v2/user/self/mfa/email/{id}/send | sso | yes | 404 | other user's id -> No EmailAuthenticator |
| GET | /api/sso/v1/user/self/roles | sso | yes | 200 | beta roles list |
| POST | /api/sso/v1/user/{uuid}/roles/beta | sso | yes | 403 | `mismatching UUID` for other user |
| GET/POST | /api/sso/v1/user/self/addresses | sso | yes | 200/201 | `user` field ignored on create |
| PUT/DELETE | /api/sso/v1/user/self/addresses/{id} | sso | yes | 405/404 | other user's address protected |
| POST | /api/sso/v1/address/validator | sso | yes | 200 | address validation |
| POST | /api/sso/v1/user/self/token/setup | sso | yes | 400 | requires client-supplied `token` |
| POST | /api/sso/v1/user/self/token/login | sso | ? | - | not tested (no token) |
| POST | /api/sso/v1/passwordless/options | sso | no | 200 | WebAuthn challenge, `allowCredentials:[]` |
| POST | /api/sso/v1/suspicious/confirm/inspect | sso | yes | 400 | requires `confirm_token` |
| POST | /api/sso/v1/password/{user} | sso | no | 400 | requires `_ubiquiti_private_key`, `captcha`, `apple_devicecheck_token` |
| PUT | /api/sso/v1/verify/password/{uuid} | sso | no | 404 | body `{password}`; user uuid is not the reset token |
| POST | /api/sso/v2/users | sso | no | 403 | `CHALLENGE_RECAPTCHA_TOKEN_REQUIRED` |
| GET | /api/sso/v1/user/self/zendesk_user | sso | yes | 405 | |
| POST | /api/sso/v1/user/self/zendesk_user | account | yes | 200 | own linked Zendesk user only; body email/name ignored (S10/S33) — Not Vulnerable |
| GET | /api/sso/v1/account-chooser | sso | yes | 200 | `{"accounts":[]}`; cookie-scoped; unauth also empty; DELETE opaque id idempotent no-op (S19/S33) — Not Vulnerable |
| POST | /zendesk/user | account | yes | 200 | A's own Zendesk user `44644434942359`; injected email/role/external_id ignored (S33) — Not Vulnerable |
| POST | /zendesk/ticket | account | yes | 201 | created ticket id 6133375 (test-owned, closed) |
| GET | /zendesk/tickets | account | yes | 200 | own tickets only |
| GET | /zendesk/tickets/closed | account | yes | 200 | |
| GET | /zendesk/tickets/ccd | account | yes | - | |
| GET | /zendesk/comments/{id} | account | yes | 403 | other user's ticket -> `FORBIDDEN` |
| POST | /zendesk/comment/{ticketId} | account | yes | 400 | requires `x-captcha-token` |
| PUT | /zendesk/ticket/{ticketId}/close | account | yes | 403 | other user's ticket |
| GET | /api/fabrics/base/msp/v1/msp | fabric | yes | 403 | `no_msp_membership` |
| GET | /api/fabrics/base/msp/v1/msp/idp-enforcement | fabric | yes | 405 | GET not allowed |
| GET | /api/fabrics/base/msp/v2/idp/directory/groups | fabric | yes | 403 | `no_msp_membership` |
| GET | /api/v2/customers/self | billing | yes | 404 | `Customer not found` |
| GET | /api/v2/customers/self/subscriptions | billing | yes | 404 | `Customer not found` |
| GET | /api/v2/products | billing | yes | 200 | public product list |
| GET | /api/v1/organizations | enterprise | yes | 200 | `{"data":[]}` |
| GET | /api/v1/devices/integrations/ssoa | cap | yes | 200 | empty collection |
| GET | /api/v1/users/integrations/ssoa/subscriptions | umr | yes | 200 | empty collection |
| GET | /api/v1/esim/devices | u5g-api | yes | 200 | empty collection |

## CORS observations
- `sso.ui.com` reflects any `Origin` whose host ends in `.ui.com` (e.g. `https://evil.ui.com`,
  `https://community.ui.com`, `https://store.ui.com`) and sets
  `Access-Control-Allow-Credentials: true`; preflight allows PUT/POST/PATCH/DELETE and
  `content-type`, `max-age=600`, `vary: origin`.
- Non-`ui.com` origins (`https://evil.com`, `null`, `https://account.ui.com.evil.com`) receive
  no `Access-Control-Allow-Origin`.
- `account.svc.ui.com` returns 403 for origins other than `https://account.ui.com`.
- Requires an attacker-controlled `*.ui.com` origin to be exploitable; no such origin identified.

## Session 9 additions (Site Manager paths config)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /api/sso/v1/jwt/token | sso | yes | 200 | HS512 JWT (uuid, is_verified, exp, ui_session_id); edge WAF needs browser UA |
| GET | /api/sso/v1/jwt/token?redirect=`<url>` | sso | yes | 302/200 | 302 only for `http(s)://*.ui.com`; -> `sso.ubnt.com/.../login/<jwt>?redirect=...` (ubnt hop 404). No external/relative/javascript redirect |
| GET | /api/sso/v1/user/{uuid} | sso | yes | 200/403 | self only; other uuid -> `mismatching UUID` |
| GET/POST | /api/sso/v1/user/{uuid}/address | sso | yes | 200/201/403 | self only; body `user` ignored on POST |
| GET/POST | /api/sso/v1/user/{uuid}/console_groups | sso | yes | 200/400/403 | self only; POST needs name+consoles |
| GET | /api/sso/v1/account-chooser?<param> | sso | yes | 200 | `{"accounts":[]}`; paramless GET -> edge 403; POST -> 405; rate-limited |
| POST | /api/sso/v1/user/self/token/login | sso | yes | 404 | no longer present |
| POST | /api/sso/v1/user/self/token/setup | sso | yes | 404 | no longer present |

## Session 10 additions
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| PATCH | /api/sso/v1/user/self/settings | sso | yes | 200 | `passwordless_enabled` persists; privilege fields (role/is_admin/uuid/email/username) ignored; PUT/POST 405 |
| GET | /api/sso/v1/user/self/login/level | sso | yes | 200 | `{level,time_left_seconds}` |
| POST | /api/sso/v1/user/self/login/level | sso | yes | 200/499 | `{password}` re-auth to L2 (password only by design) |
| POST | /api/sso/v1/user/self/login/level/refresh | sso | yes | 200/499/401 | 200 extends at L2; L1 -> 499 L2_REQUIRED; pre-MFA 401 |
| DELETE | /api/sso/v1/user/self/login/level | sso | yes | 200 | returns `{level:1}` but is a no-op on the token |
| POST | /api/sso/v1/user/self/email/verify/send | sso | yes | 204/400 | sends confirmation code to new address; used address -> 400 unique |
| POST | /api/sso/v1/user/self/zendesk_user | sso | yes | 200 | empty; body ignored; account.svc Zendesk email unchanged |
| POST | /api/sso/v1/suspicious/confirm/inspect | sso | yes | 400 | requires emailed `confirm_token` |
| POST | /create-credentials | cloudaccess | cookie | 200 | mints AWS STS creds (us-west-2) for SigV4; CORS primitive |
| GET | /invitations?type=all | cloudaccess | SigV4 | 200 | `[]` for test account; `/api/v1/invitations` is 404 |
| POST | /confirm-invitation | cloudaccess | SigV4 | 400 | body `{deviceId,verificationToken,role}`; bogus device -> DEVICE_OFFLINE; role client-controlled (VULN-20261114-001) |
| GET | /api/v1/hosts | cloudaccess | SigV4 | 200 | `{"data":[],"nextToken":null}` |
| GET | /devices | cloudaccess | SigV4 | 200 | `[]` |
| GET | /sites | cloudaccess | SigV4 | 200 | `{"sites":[],"nextToken":null}` |

## Session 12 additions (L2 authenticated, recovered session)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /api/sso/v1/account-chooser | sso | UBIC_2FA | 200 | pre-MFA returns caller's own `{opaque_id,username,email,picture_url,remembered_at}`; by design, informational |
| GET | /api/sso/v1/user/self/mfa | sso | UBIC_2FA | 401 | `is not allowed` pre-MFA; L2 -> 200 authenticator metadata (no secrets) |
| POST | /api/sso/v1/user/self/mfa/totp | sso | UBIC_2FA | 401 | pre-MFA denied; not exercised at L2 (would alter account MFA) |
| POST | /api/sso/v1/user/self/mfa/email | sso | UBIC_2FA | 401 | pre-MFA denied |
| DELETE | /api/sso/v1/user/self/mfa/email/{id} | sso | UBIC_2FA | 401 | pre-MFA denied |
| POST | /create-credentials | cloudaccess | UBIC_2FA | 401 | pre-MFA cannot mint STS credentials |
| POST | /api/sso/v1/user/self/login/level | sso | L1 | 200 | `{password}` -> `{level:2,time_left_seconds:1800}` + new UBIC_AUTH; documented password-only L2 |
| GET | /api/sso/v1/user/self/{sessions,trusted_devices,activity,addresses} | sso | L2 | 200 | own data only |
| GET | /api/sso/v1/user/{uuid}/{address,console_groups} | sso | L2 | 403 | other account -> `mismatching UUID` |
| GET/POST | /api/sso/v1/user/{uuid}[/address]?uuid=...&user=... | sso | L2 | 200/403 | params ignored; own data or 403 |
| GET | /zendesk/comments/{ticket} | account | L2 | 200/403 | own 200; cross-account A<->B 403 `FORBIDDEN` |
| GET | /api/v2/customers/self[/subscriptions] | billing | L2 | 404 | `Customer not found`; host outside approved component scope, UI-observed only |
| GET | /api/v2/products | billing | L2 | 200 | public product list (UI-observed) |
| POST | /api/sso/v1/user/self/mfa/email/{id}/verify | sso | UBIC_2FA/L1 | 401/400 | pre-MFA denied; L1 body `oneTimePassword`; cross-account -> 404 |
| POST | /api/sso/v1/user/self/mfa/email/{id}/send | sso | UBIC_2FA/L1 | 204/404 | own 204; cross-account 404 |
| POST | /api/sso/v1/user/self/mfa/totp | sso | L1 | 499 | `L2_REQUIRED` |
| POST/DELETE | /api/sso/v1/user/self/mfa/{totp,email}/{id} | sso | L2 | 404/405 | cross-account B ids -> 404; PATCH -> 405 |
| POST | /api/sso/v1/user/self/mfa/totp/{id}/verify | sso | L2 | 404 | cross-account B totp -> 404 |
| GET | /api/sso/v1/user/self/mfa/push/poll-login | sso | L1 | 400 | `Invalid session` without login push |
| GET | /api/sso/v1/user/self/mfa/push/{id}/poll-setup | sso | L1 | 404 | missing/expired setup id |
| POST | /api/sso/v1/user/self/2fa/reset | sso | L1/L2 | 404 | no route |
| POST | /api/sso/v1/user/self/2fa/backup | sso | L1/L2 | 499/201 | L1 -> `L2_REQUIRED`; L2 -> new codes |
| POST | /chat/messaging/jwt | account | L1 | 200/401 | binds JWT to session; body `email/external_id/user_id` ignored; unauth 401 |

## Session 15 additions
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /api/sso/v1/user/self/zendesk_user | sso | L2 | 200 | empty; body `external_id`/`email`/`role` ignored |
| POST | /api/sso/v1/verify/email/{email} | sso | no | 405 | `resendVerificationEmail` is config-only (no call site) |
| POST | /zendesk/user | account | L2 | 200 | body `external_id`/`email`/`role`/`id` ignored, no persistence |
| POST | /zendesk/ticket | account | L2 | 400/429 | baseline `BAD_REQUEST`; follow-up `RATE_LIMITED`; creation input/captcha-gated |

## Session 16 additions
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /api/sso/v1/user/self/roles | sso | L1 | 200 | fixed beta role list for A and B (not privilege-bearing) |
| POST | /api/sso/v1/user/self/roles | sso | L1 | 405 | `METHOD_NOT_ALLOWED`; roles not client-writable here |
| POST | /api/sso/v1/address/validator | sso | none | 204/400 | unauthenticated address validation; field errors only; CORS reflects `*.ui.com` (known class) |
| POST | /api/sso/v2/user/self/mfa/email/{id}/send | sso | L1 | 200/404/401 | own 200 + `otp_prefix`; cross-account 404; unauth 401 |
| PUT | /api/sso/v1/user/self | sso | L1 | 204/499 | `scopes`/`account_type`/`is_staff`/`groups`/`mfa_required`/`is_superadmin` not persisted; `session_ttl_seconds` -> `L2_REQUIRED` |

## Session 17 additions
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /api/sso/v1/passwordless/options | sso | none | 200 | `{user}` -> WebAuthn `publicKeyCredentialRequestOptions` (`rpId: ui.com`, `allowCredentials: []`); no user-existence oracle; unknown user hits shared 429 |
| POST | /api/sso/v1/passwordless/login | sso | none | 400/429 | `{}` -> 400 `Invalid credential payload`; malformed credential structs -> 400; schema-valid attempts -> 429 RATE_LIMITED |
| GET | /zendesk/tickets/ccd | account | L1 | 200 | `{"tickets":[],"totalTickets":0}` for A/B; no data |
| GET | /zendesk/comments?ticket_id={id} | account | L1 | 404 | query-param form not supported; path form remains owner-checked (`403` cross-account) |
| GET | /chat/queue | account | L1 | 404/200 | session-bound queue position; 404 when not queued |
| POST | /chat/queue | account | L1 | 201 | body `{userId,department}`; `userId` is optional and ignored (missing -> 201); queue/JWT remain the session user's; arbitrary `department` echoed in `queueInfo` |
| DELETE | /chat/queue | account | L1 | 204 | removes own session queue entry |
| OPTIONS | /chat/queue | account | none | 403 | `Origin: https://evil.ui.com` rejected (account.svc CORS strict) |

## Session 25 additions
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /api/sso/v1/zendesk_login | sso | none/A | 302 | NEW (not in SPA config). unauth -> `account.ui.com/login`; auth -> `ubnt.zendesk.com/access/jwt?jwt=<name/email/external_id>`. `return_to` forwarded but Zendesk normalizes -> `help.ui.com/hc`; no open redirect. CORS reflects `*.ui.com`+`ACAC:true` on 302, JWT only in `Location` (not readable) -> Not Vulnerable |
| GET | /api/sso/v1/shopify_login | sso | none | 302 | `redirect`/`return_to`/`shop`/`//`/`javascript:` ignored; fixed `account.ui.com/login?shopify=true&region=us` -> Not Vulnerable |
| GET | /api/sso/v1/user/self?callback=/jsonp=/format= | sso | A | 406/404 | no JSONP; `Accept: application/javascript` -> `406 NOT_ACCEPTABLE` |
| PUT/DELETE | /api/sso/v1/user/{uuid}/address/{id} | sso | A/B | 404 | path-form route unsupported (HTML 404); no BOLA via this path |
| POST | /api/sso/v1/user/{uuid}/address | sso | A | 403 | A -> `/user/{B}/address` = `mismatching UUID` (uuid enforced) |
| POST | /api/sso/v1/user/self/addresses `{user:B}` | sso | A | 201 | created for caller A; body `user` ignored (no owner mass-assignment) |
| PUT/DELETE | /api/sso/v1/user/self/addresses/{id} | sso | B | 404 | B -> A's address `No SSOAddress matches` -> Not Vulnerable |
| GET | https://www.ui.com/ (hostile cookies/XFH/XFP/`//`) | www | none | 200/404 | middleware rewrite `/us/en`, cookies reset EN/US; `//`/`%2f%2f` -> 404; no redirect/poisoning |

## Session 26 additions
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /api/sso/v1/password-strength | sso | none | 200 | zxcvbn score/warning only; input not reflected -> Not Vulnerable |
| POST | /api/sso/v2/password-strength | sso | none | 400 | returns policy `required` fields; input not reflected -> Not Vulnerable |
| POST | /api/sso/v1/user/self/email/verify/send `{email}` | sso | L2 | 204/400 | benign 204; CRLF -> 400 PARSE_ERROR; `%0d%0a` -> 400 invalid email; case-insensitive uniqueness -> no header injection / ATO |
| GET | /api/sso/v1/{health,version,config,csrf,user/self/*,admin,me,...} (20 paths) | sso | L2 | 404 | bounded discovery; no undocumented endpoints |
| GET | https://www.ui.com/_next/image | www | none | 404 | image optimizer disabled |
| GET | https://www.ui.com/api/* | www | none | 301 | redirects to store.ui.com (out-of-scope commerce host) |
| — | account-frame postMessage bridge (`Rw`/`Gge`/`Wge`/`kw`, Megaphone `$$`, popup `lIt`) | account | — | — | outbound PII gated by https+`NS()` allowlist (or `'*'` non-prod only); inbound `source===parent`+`kw(origin)`; popup targetOrigin=self -> Not Vulnerable |

## Session 28 additions (authenticated A L1, new build)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /api/sso/v1/user/self/device | sso | A L1 | 404 | route absent for GET; OPTIONS allows GET, POST |
| POST | /api/sso/v1/user/self/device | sso | A L1 | 400 | `{}` -> `DEVICE_ID_REQUIRED`; `{device_id}` -> `DEVICE_INFO_NOT_FOUND`; requires server-known device id; self-scoped |
| POST | /api/sso/v1/user/self/device | sso | unauth | 403 | not accessible unauthenticated |
| GET | /api/sso/v1/user/self/sessions | sso | A L1 | 200 | own sessions only; device_id null |
| GET | /api/sso/v1/user/self/trusted_devices | sso | A L1 | 200 | `[]` |

## Session 29 additions (builds unchanged; discovery + authz + type-juggling)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /.well-known/openid-configuration | sso | none | 200 | NEW. Minimal OIDC metadata: issuer, jwks_uri, `RS256` id_token, claims `sub/iss/exp`; **no** authorize/token/userinfo endpoints |
| GET | /.well-known/jwks.json | sso | none | 200 | single RSA-2048 `RS256` signing key (`kid MeSXSrMD…`); no weak/duplicate keys |
| GET | /oauth/{authorize,token,userinfo}, /api/sso/v1/oauth/authorize, /saml/metadata | sso | none | 404 | no OAuth/SAML flow exposed |
| GET | /api/fabrics/base/msp/v1/{msp,idp,idp/configuration,idp/credentials,idp/scim-token,idp/sync-targets,idp/sync-jobs/1}, /v2/idp/directory/groups | fabric | A L1 | 403 | all `no_msp_membership`; `idp/credentials` & `idp/scim-token` unauth `401` — no BAC leak |
| POST | /zendesk/search_tickets, /zendesk/search_ccd | account | A L1 | 400/403 | reCAPTCHA enforced before query (no token 400; dummy 403) |
| GET | /zendesk/tickets?requester_id={B uuid} | account | A L1 | 404 | query filter not accepted; no cross-account listing |
| POST | /api/sso/v1/login/2fa `{token: <non-string>}` | sso | pre-MFA A | 400/403 | strict string validation; `$ne`/`$gt`/array/bool rejected -> no NoSQL/type bypass |
| POST | /api/sso/v1/login & /login/email `{user/password: <non-string>}` | sso | none | 400/429 | strict string validation; no injection |
| POST | /api/sso/v1/user/self/login/level `{password}` | sso | A L1 | 403/400 | wrong/empty/missing password does not elevate; level stays 1 |
| POST | /api/sso/v1/user/self/login/level/refresh | sso | A L1 | 499 | L2 required; no refresh bypass |
| GET | /api/sso/v1/user/self?include=roles,permissions,scopes / expand=all | sso | A L1 | 200 | `include=roles` adds fixed beta role names only; `permissions`/`scopes`/`expand` null/unchanged; no secret/PII expansion |
| GET/PUT/DELETE/PATCH/POST | /api/sso/v1/user/{B uuid}/picture | sso | none | 200/405/401 | unauth GET returns public avatar URL (known excluded low); PUT/PATCH 405; DELETE/POST 401 |
## Session 32 additions (builds unchanged; untested in-scope endpoints)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /zendesk/tickets/closed | account.svc | session/L1 | 200 | A -> only A's closed ticket; B -> only B's; `requester_id`/`user`/`page` overrides ignored; unauth 401. No BOLA |
| DELETE | /api/sso/v1/user/self/sessions/{id} | sso | A L2 | 404 | cross-account B session id -> `No SessionMetadata matches`; body `session_ids`/`user` override no effect |
| DELETE | /api/sso/v1/user/self/trusted_devices/{id} | sso | A L2 | 404 | cross-account B device -> `Not found` |
| DELETE | /api/sso/v1/user/self/mfa/{totp,email}/{id} | sso | A L2 | 404 | cross-account B authenticator -> not found; B MFA list unchanged |
| POST/DELETE | /api/sso/v1/user/{uuid}/picture | sso | A | 403 | cross-account B uuid -> `mismatching UUID`; PUT -> 405 |
| POST | /api/sso/v2/users | sso | none | 400 | registration still requires `_ubiquiti_private_key` + captcha + apple_devicecheck_token |
| POST | /api/sso/v1/{verify,verify/verification-code,search/email,search/username,password} | sso | none | 404 | not routed on sso.ui.com (bundle base sso.ubnt.com, out of scope); GET /search/email/{email} remains the documented existence oracle |
| POST | /api/sso/v1/user/self/mfa/webauthn | sso | A L1 | 499 | passkey registration requires L2 (`L2_REQUIRED`); no pre-MFA/L1 passkey enrollment |
| POST | /api/sso/v1/user/self/mfa/webauthn | sso | A L2 | 200 | creates `pending` webauthn authenticator + creation options; not usable for login until verified; test key deleted (204) |
| POST | /api/sso/v1/user/self/mfa/webauthn/options | sso | A | 404 | `User or verified keys not found` when no verified passkey; pending key cannot be used -> no MFA bypass |
## Session 33 additions (minifier-only build; previously untested in-scope endpoints)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /chat/messaging/jwt | account.svc | A | 200 | Mints session-derived HS256 chat JWT (`external_id`=A uuid, `scope:user`). Body/query/header overrides (`external_id`/`externalId`/`user`/`uuid`/`email`/`scope`/`name`/`metadata`/`custom`, `X-User-Id`, `X-Identity-Id`, form body) all ignored; pre-MFA/none 401; GET 404. Not Vulnerable |
| GET/POST | /zendesk/user | account.svc | A | 200 | Returns only A's linked Zendesk user (`44644434942359`, end-user, external_id A). POST body `name`/`email`(=B)/`external_id`(=B)/`role:admin` ignored; no cross-account link or role change. Not Vulnerable |
| GET | /zendesk/tickets/ccd | account.svc | A | 200 | `{"tickets":[],"totalTickets":0}`; self-scoped. Not Vulnerable |
| GET | /zendesk/search_tickets, /zendesk/search_ccd | account.svc | A | 404 | GET not routed (POST + reCAPTCHA-gated, known). Not Vulnerable |
| GET | /api/sso/v1/account-chooser | sso | A/none | 200 | `{"accounts":[]}` authenticated and unauthenticated; no data leak. Not Vulnerable |
| GET | /geo | sso | A | 404 | real geo base is `geo.svc.ui.com` (out of scope). Not Vulnerable |
| GET | /devices/{deviceId}/application-devices | cloudaccess.svc | A/none | 403 | `Missing Authentication Token` (SigV4/STS required; A owns no devices). Unresolved |
| GET | /api/v2/organizations, /api/v2/user, /api/self/sites, /api/fabrics/.../msp-invitations, /api/v1/site-managers/devices, /api/v1/health, /unifi/fetch-sites-list, /api/users/self, /api/v1/cloud-storage/backup-summaries, /api/v1/devices/signed, /api/v2/customers/self/subscriptions, /api/v2/products/plans, /api/v1/noonlight/pricing-plans | unifi.ui.com | A | 200 HTML | All return the 1,496-byte SPA index.html fallback; real API bases are out-of-scope `*.svc.ui.com` / console `/proxy/`. Not testable in-scope |
## Session 35 additions (builds unchanged; Zendesk-create resolved; trust-device flow)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /zendesk/ticket | account.svc | A | 201 | **Correct body shape** `{ticket_form_id:31131542026135, requester:{email,name}, tags, subject, comment:{body}, custom_fields}`. With `requester`=B's email -> `201` but `requester_id`=**A (44644434942359)**; server binds requester to session. Test ticket 6186219 created as A, closed (`PUT /zendesk/ticket/6186219/close` 200). Resolves S34 `400` (wrong shape, not strict rejection). **Not Vulnerable** |
| GET | /api/sso/v1/user/self/device | sso | A L1 | 200 | Returns current server-issued pending device `eb4c3895-…` (`device_model`/`user_agent` = login UA, `device_name:""`, `simplified_agent`). Id stable across UA changes -> server-side session binding. (Corrects Session 28 `404`.) |
| POST | /api/sso/v1/user/self/device | sso | A L1 | 204 | `{device_id:"<server-issued>", device_name:"S35-test-device"}` trusts the current device; `device_name` ignored. After trust, `GET /device` -> `404` (pending consumed). Unknown UUID -> `400 DEVICE_ID_INVALID`. |
| GET | /api/sso/v1/user/self/trusted_devices | sso | A L1 | 200 | After trust: one entry with **server-side hash** `954efb42…` (not SHA-256 of the UUID), `device_name:""`, `is_current_device:true`, `last_seen_ip`/`last_seen_location`. Self-scoped. |
| POST | /api/sso/v1/user/self/device; GET /device, /trusted_devices | sso | pre-MFA (`UBIC_2FA`) | 403 | `PERMISSION_DENIED` -> no password-only trust / MFA bypass. |
| DELETE | /api/sso/v1/user/self/trusted_devices?id=<hash> | sso | A L1 | 204 | Deletes own current trusted device; the bound session then returns `401 Session expired` (self-only revocation, by design). |
| GET | /api/sso/v1/user/self/settings | sso | A L1 | 200 | Own settings; `POST` -> `405`. |
| POST | /api/sso/v1/user/self/token/setup, /token/login, /2fa/reset | sso | A L1 | 404 | Not routed on sso.ui.com. |
## Session 36 additions (builds unchanged; Zendesk html_body/collaborators negative)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /zendesk/ticket | account.svc | A | 400 | With `comment.html_body` + `collaborators:[B]` -> `400 BAD_REQUEST` (create quota 1, exhausted). Proxy validates/normalizes fields. |
| POST | /zendesk/ticket | account.svc | B | 201 | Decisive: `comment:{body,html_body:"<div>…<b>bold</b><img src=x onerror=…></div>"}` + `collaborators:[A]` -> 201 ticket 6186823, but `description`=body, `collaborator_ids:[]`, stored `html_body` = escaped plain body only. A read 403; A not a collaborator. Closed (`PUT .../6186823/close` 200). **Not Vulnerable** |
| POST | /zendesk/comment/{ticketId} | account.svc | A | 400 | Object `comment` probe -> `400 "Invalid input, reCAPTCHA token was not provided"` (`x-ratelimit-limit: 10`); reCAPTCHA enforced before schema/ownership. |
| GET | /api/sso/v1/user/self/2fa, /2fa/backup, /mfa | sso | A L2 | 405/409/200 | `2fa/backup` 405; `2fa` 409 `MFA_ALREADY_ENABLED`; `mfa` 200 metadata only; `OPTIONS /2fa/backup` 200. No reset/backup exposure. |
| GET | /api/sso/v1/user/self/settings, /picture | sso | A L2 | 200 | Own settings; picture -> `account-cdn.svc.ui.com/dee2279c-…`. Self-scoped. |
| GET | /ucore/backups, /ucore/archived-backups, /ucore/backup, /api/v1/hosts, /api/v1/sites, /devices | cloudaccess.svc (SigV4) | A | 200/404 | Empty self-owned tenant: backups `{"backups":[],"nextToken":null}`; `/ucore/backup` 404; hosts/sites empty; devices `[]`. No cross-tenant data. |

## Session 38 additions (builds unchanged; legacy www microsite + sso legal)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /api/sso/v1/legal | sso.ui.com | none | 200 | static JSON `{rev_terms:"REV2013-01-18",rev_privacy:"REV2013-01-18",rev_terms_aircrm:"REV2015-05-19"}`; no input/sink. Not Vulnerable |
| POST | /api/sso/v1/legal | sso.ui.com | none | 405 | `METHOD_NOT_ALLOWED`. Not Vulnerable |
| GET | /newsletters/ | www.ui.com | none | 200 | legacy Django page; sets `csrftoken`, `AWSALB`. No reflection sink. |
| POST | /newsletters/ | www.ui.com | none | 403 | Django CSRF required; no unauth state change. Not Vulnerable |
| GET | /support/warranty/?q= | www.ui.com | none | 200 | query percent-encoded into `og:url` + inline globals script; no XSS. Not Vulnerable |
| GET | /compliance/?q= | www.ui.com | none | 200 | same encoded reflection. Not Vulnerable |

## Session 44 additions (builds unchanged; last untested in-scope sso paths)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST | /api/sso/v1/suspicious/confirm | sso.ui.com | none (token) | 400/429 | Reachable unauthenticated; requires `confirm_token` + valid `decision` (`VALIDATION_ERROR` for bad values); `429 RATE_LIMITED`. No token bypass. Not Vulnerable |
| POST | /api/sso/v1/suspicious/confirm/inspect | sso.ui.com | none (token) | 400 | Dummy token -> `INVALID_CONFIRMATION_TOKEN`; no data. Not Vulnerable |
| PUT/GET | /api/sso/v1/legacy/user/self/email | sso.ui.com | A L2 | 403 | `AUTHENTICATION_FAILED` for empty/dummy/`oneTimePassword`; legacy change-email gated by absent `email_changeable`. No OTP bypass. Not Vulnerable |
| GET | /captcha.js | sso.ui.com | none | 302 | Static redirect to `https://www.google.com/recaptcha/api.js`; no user input. Not Vulnerable |
| GET | /robots.txt | sso.ui.com | none | 200 | `User-agent: * Disallow: /`. |
| GET | /sitemap.xml, /.well-known/security.txt | sso.ui.com | none | 404 | Not found. |

## Session 48 additions (builds unchanged; Zendesk create/update mass-assignment gap CLOSED)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| PUT | /zendesk/ticket/{ticketId} | account.svc | A | 200 | Generic update route exists (not called by SPA). `{status:"open"}` -> 200 but status stayed `Closed`; `{requester_id:B}` -> 200 but `requester_id` stayed A; combined `{subject,status,priority,assignee_id,organization_id,group_id,requester_id,tags}` -> subject changed (control) but status/assignee/org/requester unchanged. **Not Vulnerable.** |
| PATCH/POST | /zendesk/ticket/{ticketId} | account.svc | A | 404 | Only PUT is routed; PATCH/POST 404. |
| POST | /zendesk/ticket | account.svc | A | 201 | Correct body shape + `status:"solved"`,`priority:"urgent"`,`assignee_id:1`,`organization_id:1`,`group_id:1`,`requester_id:A` -> 201 ticket `6209724`, but persisted `status:"new"`, `priority:"low"`, `organization_id:null`, `assignee_id:null`, `requester_id:A`. Sensitive fields ignored (only subject/comment/tags honored). **Resolves S34 Unresolved; Not Vulnerable.** |
| GET/PUT | /zendesk/ticket/{B-ticket}, /zendesk/comments/{B-ticket} | account.svc | A | 404/403 | Cross-account read 404, update 403 (`6186823`, `6133375`), comments 403. Ownership enforced. **Not Vulnerable.** |

## Session 52 note — session cookie scope (not an endpoint change)
- `POST /api/sso/v1/login/2fa` (and login) set `UBIC_AUTH` with `Domain=.ui.com`
  (`HttpOnly; Secure; SameSite=lax`, 30-day JWT). The browser therefore sends the
  session token to third-party-hosted `*.ui.com` subdomains (`status.ui.com` ->
  Atlassian Statuspage, `help.ui.com` -> Zendesk, `secure-uploads.ui.com` ->
  SendSafely, etc.). Verified cookie attachment to `status.ui.com` and off-browser
  replay against `sso.ui.com/api/sso/v1/user/self` (200, test Account A).
  Finding `VULN-20261210-001`, excluded from `confirmed-vuln.txt` (session-token/
  third-party disclosure; not an AGENT.md §9 targeted high-impact class).

## Session 53 additions (no build delta; device-login token flow)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| POST/DELETE/OPTIONS | /api/sso/v1/user/self/token/setup | sso.ui.com | A | 404/400 | OPTIONS 200; GET 405; unauth 401; `{}` -> 400 `token` required; strict string validation (bool/array/object 400, empty 400); arbitrary numeric/string/UUID token -> 404 (no oracle, no session). No auth bypass/IDOR/mass assignment. Real device token unavailable -> ownership/replay Unresolved. |
| POST/OPTIONS | /api/sso/v1/user/self/token/login | sso.ui.com | A | 404/400 | OPTIONS 200; GET 405; unauth 401; `{}` -> 400 `token` required; arbitrary token -> 404; same validation behavior. Not Vulnerable; real token Unresolved. |

## Session 57 note (2026-12-14)
- Bundle `/api` literal coverage re-checked (105 literals) against this inventory: every
  in-scope literal (sso.ui.com/sso.ubnt.com prod base, account.svc.ui.com,
  cloudaccess.svc.ui.com) is already listed/tested. Remaining literals map to out-of-scope
  bases (billing/fabric/enterprise/ues/umr/cap/storage/ips/u5g/lte/trunking/ecomm `.svc`)
  or blocked flows. No new in-scope endpoint.
- Cache/header checks were negative: `sso.ui.com` self JSON is `private, no-cache`;
  `account.svc.ui.com/zendesk/tickets` returns 401 unauthenticated (no shared-cache leak).

## Session 58 note (2026-12-15)
- New account bundle adds one `/api` literal:
  `/api/fabrics/base/msp/v1/idp/permissions/check` on `fabric.svc.ui.com` (out of scope;
  requires MSP/organization context; not requested). Client hook `checkMspIdpPermissions`.
- All prior in-scope endpoints unchanged; fresh Account A `/user/self`, `/settings`, `/mfa`,
  `/roles`, `/addresses`, `/account-chooser` returned the same field sets as S57.
- Browser `/account` shows Managed Service Provider creation UI; observed
  `GET fabric.svc.ui.com/api/fabrics/base/msp/v1/msp` -> 403 (out-of-scope host; no testing).

## Session 60 additions (new bundle; /billing/:orgId re-added)
| Method | Path | Host | Auth | Status | Result / notes |
|--------|------|------|------|--------|----------------|
| GET | /api/v2/organizations/{orgId}/sites | enterprise.svc.ui.com | A | observed only | New `/api` literal in account bundle `index-DyXNXtzg.js`; out-of-scope `*.svc` host, not requested. |
| GET | /api/v2/organizations/{orgId}/subscriptions, /invoices/available-years | billing.svc.ui.com | A | observed only (400) | Fired by `/billing/<orgId>` with arbitrary orgId `S60TESTORG` before client redirect; out-of-scope host, no active testing. |
| GET | /v1/organizations/{orgId}/subscription-availability | storage.svc.ui.com | A | observed only (422) | Same `/billing/<orgId>` arbitrary orgId observation; out-of-scope host. |
