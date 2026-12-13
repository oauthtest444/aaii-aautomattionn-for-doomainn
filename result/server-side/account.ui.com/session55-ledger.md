# Session 55 — server-side ledger (2026-12-13)

Auth context: fresh Account A email-OTP login (L2). Account B password step only
(OTP not delivered to B mailbox this session; B session not established).

## Auth (Account A)
- POST https://sso.ui.com/api/sso/v1/login {"user":"tan.tiger5564@maildrop.cc",password:***}
  -> 499 {"required":"2fa",...} + UBIC_2FA Set-Cookie:
     Domain=.ui.com; HttpOnly; Max-Age=600; Path=/; SameSite=lax; Secure
- OTP read from Maildrop GraphQL -> POST /api/sso/v1/login/2fa {"token":"<otp>"} -> 200.
  UBIC_AUTH Set-Cookie:
     Domain=.ui.com; HttpOnly; Max-Age=2592000; Path=/; SameSite=lax; Secure
  GET /user/self -> 200, uuid d8946fad-2b8e-4cf0-82c5-5d955b57b829, twofa_enabled true.
- SameSite=lax is the controlling mitigation for the CORS observation below:
  a cross-site (evil.com) fetch does NOT attach UBIC_AUTH.

## Mass assignment — foreign reference fields (previously rate-limited in S54)
Baseline A /user/self: default_mfa=b82c4c7d-... (A email authenticator),
default_address=e18893fb-... (A address), uuid=d8946fad-...

1) PUT /api/sso/v1/user/self {"default_mfa":"a646df96-8e23-4a05-8251-01f4e0a1aa0e"}
   (that id is Account B's email authenticator, disclosed in B's 499 login challenge)
   -> 400 {"default_mfa":["Invalid pk \"a646df96-...\" - object does not exist."],
           "error":"VALIDATION_ERROR"}
   Re-read A /user/self: default_mfa unchanged b82c4c7d-...; A /user/self/mfa unchanged.
   -> server scopes authenticator lookup to the caller; foreign reference rejected.

2) PUT /api/sso/v1/user/self {"default_address":"d8946fad-2b8e-4cf0-82c5-5d955b57b829"}
   (foreign user uuid, not an address) -> 400 Invalid pk object does not exist.
3) PUT /api/sso/v1/user/self {"default_address":"11111111-1111-1111-1111-111111111111"}
   (unknown uuid) -> 400 Invalid pk object does not exist.
   -> default_address ownership validated; no cross-account reference accepted.

Status: **Not Vulnerable** for default_mfa/default_address mass assignment.
(Complement to S25 address BOLA: cross-account PUT/DELETE /addresses/{id} -> 404.)

## CORS precision re-check (cloudaccess.svc.ui.com), test Account A
- GET /invitations?type=all with Cookie UBIC_AUTH and Origin:
    https://evil.com, https://evil.ui.com, https://ui.com, null,
    https://ui.com.evil.com, https://evil.ui.com.attacker.com, https://DL.UI.COM,
    http://account.ui.com
  -> all 403 {"message":"Missing Authentication Token"} (endpoint requires SigV4);
     API Gateway generic responder echoes ACAO=<origin> + ACAC:true for every value.
     This endpoint does not authenticate via the UBIC_AUTH cookie, so no data leak.
- POST /create-credentials (the cookie-authenticated STS-minting endpoint), Origin:
    https://evil.com   -> 200 for curl, but ACAO = literal
                          "^https:\/\/(app-switcher|unifi|protect|video|ufv4)\.ubnt\.com$"
                          (not the origin) -> a browser blocks the read.
    https://evil.ui.com -> ACAO reflects https://evil.ui.com + ACAC:true
                          -> only same-site *.ui.com origins can read.
    null               -> ACAO = same non-matching regex string.
  -> Sensitive endpoint uses a strict allowlist; no arbitrary-origin credentialed read.
- Net: CORS observation unchanged in exploitability. Requires attacker JS on a
  same-site *.ui.com origin (to satisfy SameSite=lax cookie send) AND an origin the
  create-credentials allowlist reflects. No such attacker-controlled *.ui.com content
  was found in this session either. Remains Unresolved by design (not a confirmed class
  under AGENT.md §9).

## State
- No account state changed (all writes rejected). A session used test-owned creds only.
- No new high-impact finding; confirmed-vuln.txt unchanged; no Discord notification.
