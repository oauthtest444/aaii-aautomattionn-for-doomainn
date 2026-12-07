# Session 48 ledger — account.svc Zendesk create/update mass-assignment (2026-12-07T07:49Z)

- Build: `account.ui.com` `assets/index-D2KefnwA.js` sha256
  `5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea` (identical S43-S47).
  `www.ui.com`/`ui.com` reverted to `dpl=7a3f0ac4…` (previously audited S45/S46). No new code.
- Auth: fresh Account A email-OTP login (`/login` -> 499 -> maildrop OTP `315630` ->
  `/login/2fa` 200 -> `UBIC_AUTH`); `/user/self` 200. A uuid
  `d8946fad-2b8e-4cf0-82c5-5d955b57b829`, Zendesk requester `44644434942359`.

## Tests and results
| # | Test | Auth | Result | Verdict |
|---|------|------|--------|---------|
| 1 | `PUT account.svc /zendesk/ticket/6136591 {"status":"open"}` | A (own ticket) | 200, re-read status still `Closed` | Not Vulnerable |
| 2 | `PUT .../6136591 {"requester_id":"44644404389911"}` (B) | A | 200, requester still A | Not Vulnerable |
| 3 | `PUT .../6136591 {subject:"S48UPD control",status:"open",priority:"urgent",assignee_id:2275242938,organization_id:1,group_id:1,requester_id:B,tags:["s48"]}` | A | 200; only `subject` changed (control); status `Closed`, assignee `null`, requester A persisted | Not Vulnerable |
| 4 | `PATCH`/`POST .../6136591` | A | 404 | Not routed |
| 5 | `POST account.svc /zendesk/ticket` correct shape + `status:"solved"`,`priority:"urgent"`,`assignee_id:1`,`organization_id:1`,`group_id:1`,`requester_id:A` | A | 201 ticket `6209724`; persisted `status:"new"`, `priority:"low"`, `organization_id:null`, `assignee_id:null`, `requester_id:A` | Not Vulnerable (mass assignment filtered) |
| 6 | Cross-account `GET/PUT /zendesk/ticket/6186823` and `/6133375`, `GET /zendesk/comments/6186823` | A -> B | GET 404, PUT 403, comments 403 | Not Vulnerable (ownership) |

- Cleanup: created test ticket `6209724` closed (`PUT .../close` 200); list re-read requester A,
  assignee `null`. No cross-account/ticket state altered.
- This **resolves** the Session 34 "Unresolved (rate-limited)" create/update mass-assignment gap.
- Evidence: `result/server-side/account.ui.com/traffic/session48-zendesk-massassign.txt`.
- No new confirmed high-impact finding; `confirmed-vuln.txt` unchanged; no Discord notification.
