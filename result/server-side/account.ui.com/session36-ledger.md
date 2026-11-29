# Session 36 ledger — 2026-11-29T07:00Z (continuation, decision=preserved)

## Build deltas
- `account.ui.com`: unchanged `assets/index-D7cQ-F1j.js` (7,279,731 B, sha256
  `f75b4c9c740a61e5794cd7a707e81d17dad65972fe8349a39c3da8fa82fd303a`; identical to S33/S35).
- `www.ui.com`: edge serves `dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60`; no new code.
- `activate.ui.com` `assets/index-1CNh1WqS.js`; `unifi.ui.com` SPA `main-0.b06362b80fbfc61f.js`.
- Wildcard `evil.ui.com` still serves the identical Site Manager SPA; all `*.ui.com`
  302 to `account.ui.com/login?redirect=<requested>`; no open redirect.

## Zendesk `comment.html_body` + `collaborators` stored-XSS hypothesis — RESOLVED (negative)
Context: prior `VULN-20261111-001` was closed Not Vulnerable because Zendesk escapes
HTML submitted via `comment.body`. The untested question was whether the account.svc
BFF forwards a raw `comment.html_body` (rendered by the app via html-react-parser at
`index-D7cQ-F1j.js` ~6382756, `oRt=parse(html_body)`) and whether `collaborators`
could deliver the ticket to a second user.

- Bundle call site (`Jat`/`qZ` in the Zendesk fallback form) sends only
  `{ticket_form_id:31131542026135, requester:{email,name}, tags, subject,
  comment:{body}, custom_fields:[{id:31131569689239,value:form}]}`. It never sends
  `html_body` or `collaborators`.
- A `POST /zendesk/ticket` with `comment.html_body` **and** `collaborators:[B]` →
  `400 BAD_REQUEST` (`x-ratelimit-limit: 1`, exhausted; reset `1795940263`). No ticket.
- `POST /zendesk/comment/{id}` with an object comment → `400 BAD_REQUEST`
  `"Invalid input, reCAPTCHA token was not provided"` (`x-ratelimit-limit: 10`):
  comment writes are reCAPTCHA-gated before schema/ownership, so they cannot bypass
  the create-side field normalization.
- Decisive test as **B** (fresh create quota): `POST /zendesk/ticket` with
  `comment:{body:"plain fallback S36MARKB", html_body:"<div>…<b>bold</b><img src=x
  onerror=…></div>"}` + `collaborators:[A]` → **201**, ticket `6186823`.
  Response: `description` = the plain `body`; `collaborator_ids: []`;
  `custom_fields` replaced by server id `7081318973463` (client id ignored).
- `GET /zendesk/comments/6186823` as B → `body:"plain fallback S36MARKB"`,
  `html_body:"<div class=\"zd-comment\" …><p …>plain fallback S36MARKB</p></div>"`.
  The supplied `<b>`/`<img onerror>` is absent — `html_body` was dropped, only the
  escaped plain body is stored.
- `GET /zendesk/comments/6186823` as A → `403 FORBIDDEN`; A's ticket list still only
  shows its own `6138711`. Collaborator was not added, so no cross-user delivery.
- Cleanup: `PUT /zendesk/ticket/6186823/close` as B → `200` (`status:"Closed"`);
  B open list empty.
- Sink analysis (defense-in-depth): html-react-parser's `possibleStandardNames` has
  no event-handler keys, and unknown attrs are preserved only as custom DOM
  attributes; but the flow is unreachable because raw `html_body` cannot be stored.
- Status: **Not Vulnerable** (no raw HTML storage, no collaborator/cross-user
  delivery). Resolves the S35/S36 open sub-question; `VULN-20261111-001` stands.
- Evidence: `result/server-side/account.ui.com/traffic/session36-htmlbody-collab.txt`.

## Other Session 36 probes (all negative)
- `GET /api/sso/v1/user/self/2fa/backup` → `405 METHOD_NOT_ALLOWED`.
- `GET /api/sso/v1/user/self/2fa` → `409 MFA_ALREADY_ENABLED` (`"2fa is yet enabled"`).
- `GET /api/sso/v1/user/self/mfa` → `200` metadata only (authenticator `ae514c45-…`,
  email `tan.tiger5564@maildrop.cc`).
- `GET /api/sso/v1/user/self/settings` → `200`; `GET .../picture` → `200`
  `account-cdn.svc.ui.com/dee2279c-…`; `OPTIONS .../2fa/backup` → `200`.
- Cloudaccess SigV4 (`POST /create-credentials`, region `us-west-2`, service
  `execute-api`): `GET /ucore/backups` → `200 {"backups":[],"nextToken":null}`;
  `/ucore/archived-backups` same; `/ucore/backup` → `404`; `/api/v1/hosts`,
  `/api/v1/sites` empty; `/devices` → `[]`. Empty self-owned tenant; no IDOR.
- Cross-account Zendesk: B ticket `6133375` → A `GET /zendesk/ticket/6133375` `404`,
  `/zendesk/tickets/6133375` `404`, `/zendesk/comments/6133375` `403`, `PUT close`
  `403`. Ownership enforced.

## Result
- No new confirmed high-impact finding. `confirmed-vuln.txt` unchanged.
- Route ledger unchanged: **57 routes (42 done / 15 blocked)**.
- No Discord notification (notification bar not met).
