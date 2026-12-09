# Session 51 ledger (2026-12-09T11:0xZ; continuation, decision=preserved)

- Build delta: account `assets/index-ByohfFOG.js` sha256
  `e346bf4d...f89d` (+10 B vs S50 `index-CimrGal6.js`); 105 API literals and
  39 route literals byte-identical; sink/allowlist counts identical → no new code.
- www.ui.com new deploy `dpl=a1b2886a...`; 36/36 chunks audited, no app
  source→sink, no Server Action, no new endpoint/route.
- Fresh Account A email-OTP login succeeded (password → 499/mfa email
  `b82c4c7d-...` → OTP → `/api/sso/v1/login/2fa` 200 → UBIC_AUTH).
  `/user/self` 200; `/user/self/login/level` L2 (582s); sessions/trusted_devices
  (empty)/mfa/settings/addresses/activity all self-scoped 200.
  Zendesk lists requester-scoped (open [], closed = A's S48 test ticket 6209724,
  ccd []).
- New observation: `settings.passwordless_enabled=true`. `POST
  /api/sso/v1/passwordless/options {user}` unauthenticated → 200 WebAuthn
  request options (rpId ui.com, allowCredentials **empty**). No registered
  passkey exists on A, so passwordless/login cannot be completed; the flow is
  passkey-based (not email magic-link). Bounded first request only; a second
  immediate call → 429 RATE_LIMITED. No bypass attempted. Unresolved-by-design
  (no registered passkey), not a finding.
- No new confirmed high-impact finding; confirmed-vuln.txt unchanged; no Discord
  notification. Remaining routes still blocked for the documented preconditions
  (billing data / captcha / emailed tokens / passkey / MSP).
